# Fetching an address a user typed

For link previews, webhooks customers set up, imports from a URL and similar features. The risk is that someone gives you an address only your server can reach, such as `http://169.254.169.254/`, where some clouds hand out credentials.

If you only ever call a few known hosts, use a fixed list instead and refuse redirects.

## Why checking the URL first fails

- A public name can point to a private address.
- The name can change between your check and your request.
- A public page can redirect to a private one.
- `http://2130706433/` and `http://[::1]/` don't look private.
- Most HTTP libraries skip your DNS check when the address is already a number.

So check the address at the moment of connecting, on every hop.

## Node

Uses the `undici` package.

```ts
import { lookup } from 'node:dns';
import { BlockList, isIP } from 'node:net';
import { Agent, buildConnector, fetch } from 'undici';

const ranges = (list: string[], type: 'ipv4' | 'ipv6') => {
  const blocks = new BlockList();
  for (const item of list) {
    const [start, bits] = item.split('/');
    blocks.addSubnet(start, Number(bits), type);
  }
  return blocks;
};
const privateV4 = ranges(['0.0.0.0/8', '10.0.0.0/8', '100.64.0.0/10', '127.0.0.0/8', '169.254.0.0/16',
  '172.16.0.0/12', '192.0.0.0/24', '192.168.0.0/16', '198.18.0.0/15', '224.0.0.0/3',
  '168.63.129.16/32'], 'ipv4'); // the last one is Azure's internal service
const publicV6 = ranges(['2000::/3'], 'ipv6');
const specialV6 = ranges(['2001::/23', '2001:db8::/32', '2002::/16', '3fff::/20'], 'ipv6');

function isPublic(ip: string) {
  if (isIP(ip) === 4) return !privateV4.check(ip, 'ipv4');
  return publicV6.check(ip, 'ipv6') && !specialV6.check(ip, 'ipv6');
}

const connect = buildConnector({
  timeout: 5_000,
  lookup(host, options, done) {
    lookup(host, { ...options, all: true }, (error, found) => {
      if (error) return done(error, '', 0);
      if (!found.length || !found.every((entry) => isPublic(entry.address))) {
        return done(new Error('Address not allowed'), '', 0);
      }
      if (options.all) return done(null, found);
      done(null, found[0].address, found[0].family);
    });
  },
});

const agent = new Agent({
  connect(options, done) {
    const host = options.hostname.replace(/^\[|\]$/g, '');
    const portAllowed = ['', '80', '443'].includes(String(options.port ?? ''));
    if (!portAllowed || (isIP(host) && !isPublic(host))) return done(new Error('Address not allowed'), null);
    connect(options, done);
  },
});

export async function fetchUserUrl(input: string, maxBytes = 1_000_000) {
  const url = new URL(input);
  if (!['http:', 'https:'].includes(url.protocol)) throw new Error('Address not allowed');
  const response = await fetch(url, { dispatcher: agent, signal: AbortSignal.timeout(10_000) });
  const parts: Uint8Array[] = [];
  let size = 0;
  for await (const part of response.body ?? []) {
    size += part.length;
    if (size > maxBytes) throw new Error('Response too large');
    parts.push(part);
  }
  return { status: response.status, type: response.headers.get('content-type'), body: Buffer.concat(parts) };
}
```

Also:
- Add any public addresses your own network uses inside, such as its cloud IPv6 range, and any service that trusts your server's address.
- Require sign-in or a limit, or strangers can use your server to send traffic.
- Send no cookies, tokens or internal headers.
- Show the user a plain "couldn't load that address". The real error tells them what's inside your network.
- Treat what comes back as untrusted text. Escape it before showing it.

If you route these requests through an outbound proxy, the proxy does the connecting, so it must do the checking.

## Try these

Each should be refused: `http://127.0.0.1/`, `http://127.1/`, `http://2130706433/`, `http://[::1]/`, `http://[::ffff:127.0.0.1]/`, `http://localhost/`, `http://169.254.169.254/`, a public page that redirects to any of them, and a name you own that points to `10.0.0.1`.
