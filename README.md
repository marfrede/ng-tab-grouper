# Tab Grouper for Angular

**Keeps the files of an Angular component next to each other in your tab bar.**

![Tab Grouper for Angular in use](./ng-tab-grouper.gif "Tab Grouper for Angular in use")

_Normally VS Code opens a file next to whichever tab is active, so a component's files end up scattered._

With this extension, a newly opened file is moved **next to its siblings**: the open tabs of the same component, inserted at its alphabetical position among them.

```
user-card.component.html   user-card.component.scss   user-card.component.spec.ts   user-card.component.ts
```

Works with both the classic naming (`user-card.component.ts`) and the Angular 20+ style (`user-card.ts`).

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `angularTabGrouper.sameFolderOnly` | `true` | Only treat files in the same folder as siblings, so unrelated files like `index.ts` aren't placed together. |

## Known limitations

- Files that share a name up to the first dot are placed together even if they aren't one component (e.g. `user.ts` and `user.service.ts`).
- Only newly opened files are placed. Tabs that were already open, or that you drag around yourself, are left alone.
- Pinned tabs and files opened in the background (without focus) are skipped.
- Only regular files on disk are placed (no diff views, notebooks or untitled files).
- Placement happens within one editor group (split pane), not across them.

To see why a tab wasn't moved, check **Output → Tab Grouper for Angular**.

## License

[EUPL-1.2](LICENSE)

Angular logo by Google, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
