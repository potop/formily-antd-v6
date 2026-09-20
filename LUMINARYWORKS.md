# LuminaryWorks validation note

We merged Ant Design 6 / React 19 adaptations from this repository together with sibling community work, and validated them in production-like usage:

| | |
|---|---|
| Maintained fork | https://github.com/LuminaryWorks/formily-antd-v6 |
| npm | [`@luminaryworks/formily-antd-v6`](https://www.npmjs.com/package/@luminaryworks/formily-antd-v6) `@1.0.0` |
| Product | **LuminaryWorks → DataLuminary → DataView** chart property panels (Formily `SchemaField`) |
| Runtime | `antd@6.6.4` + React 19 |
| Upstream PR | https://github.com/formilyjs/antd/pull/61 |

## Credits / sources we merged

- https://github.com/formilyjs/antd/pull/59
- https://github.com/potop/formily-antd-v6 (`@potop/formily-antd-v6`) — primary baseline
- https://github.com/bobfw/antd-sync (`formily-antd-sync`) — Drawer DOM selectors / prefixCls
- https://github.com/thienvu18/antd (`@thienvu18/formily-antd-v6`) — React 19 style hook / Modal typing

DataView unit test `chartPropertyForm.antd.test.tsx` passed. Until official `@formily/antd-v5` ships antd 6 support, LuminaryWorks will keep publishing the scoped package above.

This note is informational; feel free to close if you prefer not to keep it in-tree. Code follow-ups in this PR contribute back small fixes we needed on top of the merge.
