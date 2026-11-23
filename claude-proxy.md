# Claude Code through a proxy

Claude Code connects to Privoxy at `127.0.0.1:8120`. Privoxy forwards requests to an authenticated SOCKS5 proxy. Firefox uses the same proxy for selected domains.

## Privoxy on Fedora

Install Privoxy and prepare its user configuration.

```sh
sudo dnf install privoxy
install -d -m 700 ~/.config/privoxy
touch ~/.config/privoxy/config
chmod 600 ~/.config/privoxy/config
mkdir -p ~/.config/systemd/user
```

Set the upstream credentials in `~/.config/privoxy/config`. Replace the uppercase placeholders with your provider's values.

```conf
confdir /home/evgn/.config/privoxy
templdir /etc/privoxy/templates
listen-address 127.0.0.1:8120
forward-socks5 / PROXY_USER:PROXY_PASS@PROXY_HOST:PROXY_SOCKS_PORT .
toggle 0
socket-timeout 600
keep-alive-timeout 60
max-client-connections 512
debug 4096
debug 8192
```

Save the user service as `~/.config/systemd/user/privoxy-claude.service`.

```ini
[Unit]
Description=Privoxy for Claude Code
After=network-online.target

[Service]
ExecStart=/usr/sbin/privoxy --no-daemon %h/.config/privoxy/config
Restart=always
RestartSec=3
LimitNOFILE=4096

[Install]
WantedBy=default.target
```

Start the service and confirm that the reported IP belongs to the proxy before configuring clients.

```sh
systemctl --user daemon-reload
systemctl --user enable --now privoxy-claude
curl -x http://127.0.0.1:8120 https://ipinfo.io/json
```

## Claude Code

Merge these entries into `env` in `~/.claude/settings.json` and `~/.claude-work/settings.json` (the work profile's `CLAUDE_CONFIG_DIR`).

```json
{
  "env": {
    "HTTPS_PROXY": "http://127.0.0.1:8120",
    "HTTP_PROXY": "http://127.0.0.1:8120",
    "NO_PROXY": "localhost,127.0.0.1,::1,.local"
  }
}
```

OpenSnitch blocks direct connections from the Claude Code executable. Install `opensnitch` with DNF. In `/etc/opensnitchd/default-config.json`, set `ProcMonitorMethod` to `proc` and `Internal.FlushConnsOnStart` to `false` to preserve existing connections on startup.

Create these permanent, enabled rules in `/etc/opensnitchd/rules/`. Give all three precedence and match the process path with the regex `^/home/evgn/\.local/share/claude/versions/`.

| Rule name | Destination network | Action |
| --- | --- | --- |
| `000-claude-allow-loopback` | `127.0.0.0/8` | Allow |
| `000-claude-allow-loopback6` | `::1/128` | Allow |
| `001-claude-reject-direct` | Any | Reject |

Start the firewall with `sudo systemctl enable --now opensnitchd`. The rules apply while the daemon runs. Shell commands launched by Claude inherit the proxy variables and follow their own firewall rules.

## Firefox

Save the following as `~/.config/privoxy/claude.pac`. It routes the listed domains and their subdomains through Privoxy, including two sites used for IP checks.

```js
function FindProxyForURL(url, host) {
  host = host.toLowerCase();
  var domains = ["claude.ai", "claude.com", "anthropic.com", "claudeusercontent.com",
                 "browserleaks.com", "maxmind.com"];
  for (var i = 0; i < domains.length; i++) {
    if (host === domains[i] || dnsDomainIs(host, "." + domains[i])) {
      return "PROXY 127.0.0.1:8120";
    }
  }
  return "DIRECT";
}
```

Open `about:profiles`, find the active profile's **Root Directory**, and add these lines to its `user.js`.

```js
user_pref("network.proxy.type", 2);
user_pref("network.proxy.autoconfig_url", "file:///home/evgn/.config/privoxy/claude.pac");
user_pref("network.proxy.failover_direct", false);
user_pref("media.peerconnection.ice.proxy_only_if_behind_proxy", true);
```

Restart Firefox. Compare the `ip=` lines on [Claude](https://claude.ai/cdn-cgi/trace) and [Cloudflare](https://www.cloudflare.com/cdn-cgi/trace). Claude should show the proxy IP and Cloudflare your usual IP.

## Changing the upstream or diagnosing a failure

Edit `forward-socks5` in `~/.config/privoxy/config`, run `systemctl --user restart privoxy-claude`, and repeat the curl check above. For connection errors, check `journalctl --user -u privoxy-claude -n 30`. If curl works but Claude Code cannot connect, check the OpenSnitch rules and `/var/log/opensnitchd.log`.
