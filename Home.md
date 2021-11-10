Welcome to the cuddlefish wiki!

## TODO:

- VSCode extension

  - [ ] clean up README
  - [ ] set up an icon
  - [ ] disallow commenting on empty lines
  - [ ] how to set hasura endpoint via env var for development mode?
  - [ ] send feedback (make clicking the toolbar button do send feedback?)
  - [ ] speed up comment creation (seems like we are hitting github's auth endpoint every time?)
  - [ ] Link in email that opens up straight to extension on the right file/line!
  - [ ] disallow commenting on lines from commits that are not pushed yet. See https://stackoverflow.com/questions/2016901/viewing-unpushed-git-commits.
  - [ ] subscribe for updates
  - [ ] Use the reply `label` attribute to show "code author", "code committer", etc.
  - set up "bundling"
    - https://code.visualstudio.com/api/working-with-extensions/bundling-extension
    - esbuild bundling docs don't work: https://github.com/microsoft/vscode/issues/136831
  - verify publisher
    - https://code.visualstudio.com/api/working-with-extensions/publishing-extension#verify-a-publisher
  - Use WASM libgit2 in place of the git binary.
    - https://github.com/libgit2/libgit2/issues/5059
    - https://www.npmjs.com/package/libgit2.js
    - https://github.com/petersalomonsen/wasm-git
  - publish from CI
    - https://code.visualstudio.com/api/working-with-extensions/continuous-integration#automated-publishing

- API

  - [ ] figure out how to set up next.js logging
  - [ ] check that insert_comments_webhook is receiving requests from hasura with `API_SECRET`
    - [ ] all the env vars should be in place. just need to tell hasura to send that header

- Hasura

  - [ ] Update description of the comments table, now that the TODO should be done there
  - Hasura issues:
    - M1 support: https://github.com/hasura/graphql-engine/issues/6337
    - read-only hasura console: https://github.com/hasura/graphql-engine/issues/7728
    - postgres 14 support: https://github.com/hasura/graphql-engine/issues/7676
    - hasura console over SSH doesn't work (https://github.com/hasura/graphql-engine/issues/4926 and https://github.com/hasura/graphql-engine/discussions/7789)

- Sending email

  - [ ] include code snippet syntax highlighting? (shiki? how is the line highlighting with hover accomplished here: https://fatihkalifa.com/typescript-twoslash)
  - [ ] markdown syntax highlighting? (see https://github.com/antfu/markdown-it-shiki)

- Receive email

  - [ ] lookup email address in hasura before github

- [ ] disallow empty comments in startthread
- [ ] email notifications for new user signups
- [ ] write an AddComment mutation, disallow empty comments
- [ ] Comment reactions
- [ ] Migrate away from rust api
  - [ ] migrate hasura_auth_webhook to next.js
  - [ ] migrate startthread to next.js
- [ ] switch to mailgun
- [ ] set up log alerting
- [ ] set up test suite (jest?)
  - [ ] test github functions