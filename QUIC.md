Caddy 0.9 has experimental QUIC support, powered by [lucas-clemente/quic-go](https://github.com/lucas-clemente/quic-go). To try it, run caddy with the `-quic` flag:

```
$ caddy -quic
```

**(Note: Caddy 0.9 is not yet available; you will have to [build from source using the 0.9-wip branch](https://github.com/mholt/caddy/tree/0.9-wip).)**

Sites that you serve with TLS will be shuttled over the wire by QUIC.

As for the client-side, you will probably have to run Chrome with special parameters. On a Mac (replace YOUR_SITE with your site's hostname):

```
$ /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
    --user-data-dir=/tmp/chrome \
    --no-proxy-server \
    --enable-quic \
    --origin-to-force-quic-on=YOUR_SITE:443 \
    --host-resolver-rules='MAP YOUR_SITE:443 127.0.0.1:443' 'https://YOUR_SITE/'
```


### Benefits of QUIC

QUIC accelerates TLS handshakes to just 1 round trip and avoids TCP slow start. It's still an experiment but we hope to see it become more mainstream as "quicly" as possible!


### Troubleshooting

First, make sure your domain name is properly set in your Caddyfile and the command to launch Chrome _in all places_.

Next, your site must use a real, trusted certificate (at least, that's the case at time of writing).

If that's all good and if you're even just a little bit savvy with Go, then you could add `import "github.com/lucas-clemente/quic-go/utils"` and call `utils.SetLogLevel(utils.LogLevelDebug)` somewhere in Caddy's main() function. That will provide very detailed output. (Note that this log utility is not meant to be a public API.)

When you go to `chrome://net-internals/#events` you should see some QUIC events marked in red.

These tips are taken from https://github.com/mholt/caddy/pull/857 - *but please do not use that thread as a support forum!*

If you still have troubles, report the issue at https://github.com/lucas-clemente/quic-go/issues. Thanks!


### Feedback and Contribute

As this is an experiment that we really want to see succeed, please let us know of any bugs/questions/suggestions - get involved! If your feedback is QUIC-related, please take that up in the quic-go repo.