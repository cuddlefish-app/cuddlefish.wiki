Welcome to the cuddlefish wiki!

As much as possible we try to 1-index line number in the backend and hasura. VSCode OTOH uses 0-indexed line numbers.

## TODO

- [ ] migrate startsession to next.js (this one is highest priority since the current github request logic is custom and brittle, better to use octokit)
- [ ] Invalid email detection
  - `<drshrey@Shreyass-MacBook-Pro.local>`
    - we can ignore anything ending in `.local`: https://en.wikipedia.org/wiki/.local

- VSCode extension

  - [ ] show warning when commenting on a line that does not have a valid email
  - [ ] warn the user if their personal git config email is not valid
  - [ ] improve extension activation time (don't do any blocking network requests in `activate`!!!)
  - [x] fix "no threads on lines" bug
  - [ ] fix dev mode commands showing up in prod
  - [ ] send feedback (make clicking the toolbar button do send feedback?)
  - [ ] implement some mechanism to check the validity of session tokens in the extension and replace them as necessary
  - [x] how to set hasura endpoint via env var for development mode?
  - [x] disallow commenting on empty lines
  - [x] clean up README
  - [x] speed up comment creation (seems like we are hitting github's auth endpoint every time?)
  - [ ] set up an icon
  - [ ] private repo -> interest form
  - [ ] open line in github
  - [ ] email link -> open vscode -> show readonly file with comment thread
  - [ ] disallow commenting on lines from commits that are not pushed yet. See https://stackoverflow.com/questions/2016901/viewing-unpushed-git-commits.
  - [ ] subscribe for updates
  - [ ] Use the reply `label` attribute to show "code author", "code committer", etc.
  - [ ] lowprio: what's up with that collapse button?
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
  - [ ] fix "Error: not enough input" (can't reproduce)

- API

  - [ ] Migrate away from rust api
    - [ ] migrate hasura_auth_webhook to next.js
    - [ ] migrate startthread to next.js
  - [ ] figure out how to set up next.js logging
    - https://stackoverflow.com/questions/62698092/how-to-log-all-routes-in-nextjs
  - [ ] log all sent email addresses/subjects
  - [x] check that insert_comments_webhook is receiving requests from hasura with `API_SECRET`
    - [x] all the env vars should be in place. just need to tell hasura to send that header

- Hasura

  - [x] Update description of the comments table, now that the TODO should be done there
  - [x] pass API_SECRET to insert_comments_webhook
  - Hasura issues:
    - M1 support: https://github.com/hasura/graphql-engine/issues/6337
    - read-only hasura console: https://github.com/hasura/graphql-engine/issues/7728
    - postgres 14 support: https://github.com/hasura/graphql-engine/issues/7676
    - hasura console over SSH doesn't work (https://github.com/hasura/graphql-engine/issues/4926 and https://github.com/hasura/graphql-engine/discussions/7789)
    - can't use base types as action output: https://github.com/hasura/graphql-engine/issues/7805

- Sending email

  - [x] reinstate sendgrid dns settings
  - [ ] include code snippet syntax highlighting? (shiki? how is the line highlighting with hover accomplished here: https://fatihkalifa.com/typescript-twoslash)
  - [ ] markdown syntax highlighting? (see https://github.com/antfu/markdown-it-shiki)
  - [ ] lowprio: auto link @-links

- Receive email

  - [ ] lookup email address in hasura before github

- [x] disallow empty comments in startthread
- [ ] email notifications for new user signups
- [ ] write an AddComment mutation, disallow empty comments
- [ ] Comment reactions
- [ ] set up log alerting
- [ ] set up test suite (jest?)
  - [ ] test github functions

## Dev port mapping

- 3000: CRA web frontend (legacy?)
- 3001: rust api
- 3002: next.js
- 5432: postgres
- 8080: hasura
- 9695: dev hasura console 
- 11111: prod hasura console

## Email service choices

- SendGrid: Pros: can set Message-Id, In-Reply-To, References headers. Cons: shitty SDKs, seems to be insecure
- AWS SES: Pros: cheap, secure. Cons: can't set Message-Id (but can retrieve it), hard/impossible to set In-Reply-To, have to get out of sandbox
  - message-id: https://forums.aws.amazon.com/message.jspa?messageID=262855
  - in-reply-to: https://stackoverflow.com/questions/61241772/is-it-possible-to-set-the-in-reply-to-header-on-outgoing-emails-with-aws-ses-b
- Mailgun: Pros: developer friendly, secure. Cons: expensive, maybe can't set Message-Id?
  - message-id: https://help.mailgun.com/hc/en-us/articles/360012289953-How-to-Find-a-Message-ID
  - maybe we can set message-id?: https://stackoverflow.com/questions/48150770/how-do-i-set-a-custom-message-id-in-a-mailgun-email
- Postmark: Pros: looks easy to use. Cons: expensive, doesn't look developer friendly, how do I set Message-Id?

## Backend engineering choices

### Rust

- Pro: performant
- Pro: sane, strong type system
- Con: graphql_client is not well supported, not always type safe (https://github.com/graphql-rust/graphql-client/issues/357, https://github.com/graphql-rust/graphql-client/issues/265, https://github.com/graphql-rust/graphql-client/issues/218, https://github.com/graphql-rust/graphql-client/issues/97)
- Con: no GC is a little annoying sometimes

### Typescript

- Pro: type system is impressively strong, yet flexible
- Pro: good library ecosystem
- Con: errors in `Promise`s can be silently lost
- Con: graphql type codegen is shockingly still not that great. Apollo's codegen doesn't seem to be very well supported these days. graphql-code-generator is not perfect either (https://github.com/dotansimha/graphql-code-generator/issues/6916).
