# Tab Grouper for Angular

A VS Code extension that moves a newly opened tab next to the open tabs of related files, so the files of one Angular component stay together in the tab bar.

## Language

**Stem**:
The part of a file name before its first dot, compared without regard to case: `user-card` for `user-card.component.ts`.
_Avoid_: Base name, component name

**Siblings**:
Open tabs whose files share a **Stem** (and, by default, a folder) with the tab being placed. They usually belong to one Angular component, but not always: in Angular 20+ naming, `user.ts` and `user.service.ts` are **Siblings** too.
_Avoid_: Group, tab group, component files

**Editor group**:
VS Code's own term for one split pane with its own row of tabs. **Placement** only happens within a single **Editor group**.
_Avoid_: Group, pane

**Placement**:
Moving a newly opened tab to its alphabetical position among its **Siblings**. Tabs that are already open are never placed again.
_Avoid_: Grouping, sorting
