# Contributing to agentwall-registry

## Adding a policy

1. Create `policies/<toolname>.yaml`
2. Follow the policy syntax in the [AgentWall README](https://github.com/agentwall/agentwall)
3. Add a comment block at the top explaining what the tool does and why each rule exists
4. Add a row to the table in `README.md`
5. Open a PR

## Adding a bundle

1. Create `bundles/<name>.yaml`
2. Combine policies from existing files — copy the full rule blocks, don't use `import`
3. Add a comment header listing which policies are included
4. Add a row to the bundles table in `README.md`
5. Open a PR

## Rule guidelines

- Prefer `block` for irreversible operations (deletion, sends, pushes to prod)
- Prefer `ask` for reversible-but-risky operations
- Prefer `warn` for operations that should be audited but not interrupted
- Every rule must have a `reason` — it appears in the approval UI
- IDs must be unique within a file, kebab-case, prefixed with the tool name

## Testing

Test your policy against AgentWall locally:

```bash
agentwall policy validate policies/mytool.yaml
```

## License

By contributing, you agree your contributions are licensed under Apache 2.0.
