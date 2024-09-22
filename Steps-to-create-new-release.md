1. Merge a PR that updates the version in `Cargo.toml`, such as https://github.com/kampersanda/elinor/pull/20.
2. Create a new tag, such as:

   ```
   git tag v0.2.0
   git push origin v0.2.0
   ```

3. Create a new release from the tag, such as https://github.com/kampersanda/elinor/releases/tag/v0.2.0.

Then, the new crate will be published through GitHub Actions, such as https://github.com/kampersanda/elinor/actions/runs/10978405930/job/30481540115.