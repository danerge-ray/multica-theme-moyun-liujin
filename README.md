# Lisa for Multica

墨韵鎏金主题

| Light | Dark |
| --- | --- |
| ![Lisa, light mode](screenshots/light.png) | ![Lisa, dark mode](screenshots/dark.png) |

Install it from **Settings → Appearance → Manage → Import theme** in Multica, using `theme.zip` from the [latest release](../../releases/latest).

## Develop

From a checkout of [multica-ai/multica](https://github.com/multica-ai/multica):

```bash
pnpm theme:check ../multica-moyun-liujin                        # validator and WCAG contrast checks
pnpm theme:preview ../multica-moyun-liujin --out screenshots    # light.png and dark.png
```

To release, bump `version` in `manifest.json`, tag the commit with the same version (`v1.0.1`), and push the tag. The release workflow attaches `theme.zip`.

## License

The theme is MIT licensed.
