# Changelog

All notable changes to **AlianHub** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Starting from the next release, entries below this section are generated
automatically by [release-please](https://github.com/googleapis/release-please)
from [Conventional Commits](https://www.conventionalcommits.org/) on `main`.

> 💡 **For maintainers:** never edit the auto-generated sections by hand —
> release-please will overwrite your changes on the next release cycle.
> If you need to amend changelog wording, edit the source commit message
> and force-push, then re-run the release workflow.

---

## [16.0.0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/compare/v15.1.0...v16.0.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **connectors:** the Outlook connector is removed. Existing Outlook connections are closed and their tokens retired by migration 091; members remove the app at account.microsoft.com.

### 🚀 Features

* **agents:** a batch takes fifty changes, and a setup plan holds a rollup and its view ([7436d68](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7436d68599fe2a657816835f995ae83a0eacc640))
* **agents:** a built-in Workspace Guide for new workspaces ([97f61e2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97f61e26c3eef117cea5df918199bd47a3894225))
* **agents:** a built-in Workspace Guide for new workspaces ([b5bf33b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5bf33b518d37517f92bfacc132bcb3defd24f25))
* **agents:** a company blueprint picker ([b01c903](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b01c903fb1b98427d81b8cbf17393b3a24a7c5ba))
* **agents:** a connected agent sets up a project from one plan ([8f9b036](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8f9b036f99133905ad40d6897fa5356537f009ec))
* **agents:** a person's connected AI is shown beside them and can be handed a task ([69e02c2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69e02c2db3b09bd655393cd2924cf908c1a470cf))
* **agents:** a plan is approved part by part on Home and on the Approvals page ([57f0163](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/57f0163b0a0331b9bc6ff0df341b14eca7295490))
* **agents:** a project's daily look files what its rules find ([e853e6b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e853e6b0a0d14397a6724b4317aaaf4172a3ef46))
* **agents:** a project's own policy for agents ([b207d40](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b207d40dd8ec0d1df2b0ff37e4752cdc1018233f))
* **agents:** a project's policy for agents ([15ad9d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/15ad9d92222b453a033dfcaa58169e0eef020093))
* **agents:** a role's who-it-is line reads the workspace's tuned playbook ([b02bc51](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b02bc51204c1c3ecb49274d007ffd481ae12ef02))
* **agents:** a Team filter in the catalogue shows each team's roles ([4a5b059](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4a5b059474659021ab5094bac73a0cffcdb28de3))
* **agents:** a team pack brings its starter rules and proposes its tags ([baa5a69](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/baa5a69e4f97df886a9e49885791bae901de37ab))
* **agents:** a team pack creates one agent per role ([dbddffc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dbddffc54fa7c03cdbc0ffb054da4f6efb93a911))
* **agents:** a work queue a connected agent lists, claims and releases over MCP ([34f2ce3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/34f2ce3d689166aaa3c68d62314ea3c8e6c93b21))
* **agents:** a workspace may tune a role playbook ([6c2e10a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6c2e10a0c0e0c8bf0feed0c78ea7d8967d7cf954))
* **agents:** agents use only the connectors ticked on them ([7ba310a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7ba310a0aafc3bd6e44d77b6f07561843e6c7397))
* **agents:** an agent can play a role, and the dispatcher keeps to its projects ([1e65e2b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1e65e2ba611fa542866b4b0bf5d81440b75dcd95))
* **agents:** edit dispatcher roles, rules and needs routing on the project ([2bb9aed](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2bb9aed608b312783b01aa59ba1822401be2d057))
* **agents:** every role playbook names its team ([7352eca](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7352eca3af601bfe84d87daec48342d66f7ad2ba))
* **agents:** keep an approval as a standing one, and a typed decline reason as a note ([a495812](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a495812410ae6d6a93323ac731420dc62bab1b7b))
* **agents:** make a connection's changes wait past ten tasks in ten minutes ([cf31e0e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cf31e0ed4b6448c9a43be73bc99acf0d8bed1670))
* **agents:** name your own connected ai with @ in chat ([86d4cbc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/86d4cbc2908e9d970a5515cc07d46cc481d06289))
* **agents:** one item per agent, a project limit, a pause and a stale-read refusal ([cda0e77](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cda0e77c963d595bd5588e7f5e06c3605c3619bc))
* **agents:** one route turns a team pack's roles on in projects, undoable ([4d7bd17](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4d7bd173f3874b73ec45c869614c1b40751d5c62))
* **agents:** owners and admins set the workspace's check before Done in the web app ([02106bd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/02106bda1150a9b38296ea5ab86fe5f599cf1450))
* **agents:** refuse a queue claim where the project holds agent writes for a person ([b129698](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b129698b6077241b7eec70d30475ef3c01ba4012))
* **agents:** relay dispatcher changes to the company's open pages ([0f96ea6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0f96ea638766ef115d5f270d6bc3ee11a9499719))
* **agents:** reply in a thread, read a doc's versions, and a timesheet week over MCP ([f8abe6c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f8abe6c82e1c25c29d730f5462ea7f74a28255e2))
* **agents:** role hand-overs as workflow steps and the ready-made team workflows ([98be301](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/98be30181704efdd4c9af1373486295327d5df97))
* **agents:** role hand-overs as workflow steps and the ready-made team workflows ([dca4949](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dca4949aba4d2f498f19e19d92734b6c49e586b1))
* **agents:** role playbooks as prompts and skills for the connected ai ([bc5abcf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bc5abcfdb64ce99ebe394d66211eb3a3ae30e2c8))
* **agents:** show in List, Table and Board which tasks an agent is working on ([788b296](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/788b2967c6b3e12e76c5b789db7b393ff291252c))
* **agents:** show the dispatcher's role on a task and its mode on the project ([1dc3745](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1dc374540929dd06aa6ec77cd0238c5823b06e07))
* **agents:** show who holds a work queue item, and take it back or hand a task over ([fce3019](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fce3019588f64b6e645b2cb27d56048972fa046c))
* **agents:** store dispatcher settings and routing decisions ([b95d35c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b95d35cc045d2a02eaa4c38a65c06c02d2e004cd))
* **agents:** store the agent behind a task change, show it, and mark its events ([fdb18fd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fdb18fd726c364494a66391f405fcd4d54a2f8ac))
* **agents:** team packs page turns a pack on in chosen projects, with undo ([23569d3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/23569d3736c7e93f7045173c7173da4cbd57c70d))
* **agents:** team packs: a Team filter in the catalogue and one-click packs ([e28e2f1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e28e2f11fab8aa6892ba82daddb7600019651879))
* **agents:** the company view, an org chart and a flow board ([457cb0b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/457cb0bc3b8a06acd0eb89b9b90e3f953d5c5a34))
* **agents:** the connected AI in the member list, the assignee picker and @ in a comment ([44287ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/44287ac9b3cd46b6929bfdfb145c8ea4969f7528))
* **agents:** the dispatcher may guess a role with a model ([798f0ae](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/798f0ae1253f1e4f044d7a91366c17eedcdeb76a))
* **agents:** the dispatcher routes a task to a role in suggest or apply mode ([08f6904](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/08f6904523c31039bc6cd19151a42b96d54dc57d))
* **agents:** the model guess reads each role's who-it-is line per workspace ([2954068](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2954068ffb6b1f9c22b8f2883f4e88454a6abf82))
* **agents:** the project manager triages new tasks with the server model ([842f72c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/842f72c47cf5ac93a5c64fed8c2a6d16a8346b3a))
* **agents:** the project manager triages new tasks with the server model ([be1e314](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/be1e3146a2f1c1bd984989589c319bd86dd6dc63))
* **agents:** the project's agent settings on its detail screen ([a09e353](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a09e3535830e37bf085c7061b8e233c65b5240d9))
* **agents:** the thirty-fifth batch: the company view, tuning a role playbook, the dispatcher's model guess ([27620d5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/27620d5ffe72bbab3c6e3ebbc031c3a6ab686e5d))
* **agents:** the thirty-second batch: same-named fields asked, live view tabs, tag.create and search filters ([513b657](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/513b6577093156bad7a486eb42d46aa3a13cde1e))
* **agents:** the thirty-seventh batch: pack starter rules and tags, one agent per role ([49e8ad9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49e8ad9a9f5d269db34befb2b704e1a6bf761830))
* **agents:** the thirty-sixth batch: clinic playbooks and the company blueprint picker ([33a72e4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33a72e4bc648e4ee9a7e0f7e68eac6c5439ec372))
* **agents:** the thirty-third batch: role playbooks, role prompts and skills, the dispatcher in suggest mode ([f8c51d2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f8c51d24e66106f9f7eb1f8087b6bd0f6a9fbc04))
* **agents:** the twenty-ninth batch: replies in a thread, doc versions, a timesheet week, uploads ([6437177](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/643717774a69903fa3ca401ac9e6c1ec8683738f))
* **ai:** a daily AI budget for the workspace ([7717341](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7717341234135fcbbb19c705791f47fce8307974))
* **ai:** a plan can add a project dashboard ([d8163b5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d8163b5710b8dc49928f66cb1de8cd007ca34fb0))
* **ai:** a plan can add a project dashboard ([b7ecdee](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b7ecdeedd19b4c69be7fb66f7051cadbed1ebc12))
* **ai:** agents and skills by role, with owner/admin approval ([49dff9e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49dff9ef965785451a9a488e5738a6fed013ce9b))
* **ai:** ai access by role, with owner/admin approval for agents and skills ([4a3041f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4a3041f379d5c2913f7f8ea2727684253a906e3a))
* **ai:** an approved project shows at once, a batch is one AI Inbox card, plain action words ([b90a5bf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b90a5bf6b011f28c03a06dc282381ec8ea52ba27))
* **ai:** connectors in the AI chat ([3395c59](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3395c5932f6a2891207c5856383b9be69ac8c9ca))
* **ai:** guide people through handing tasks to their own Claude Code ([e0721bc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e0721bc8541f0203d97689f9fb67077e217b1882))
* **ai:** guide people through handing tasks to their own Claude Code ([4e897f3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4e897f339d298db899c0458fea0f42771776bdd5))
* **ai:** per-role ai rights in security & permissions ([289de4c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/289de4cb73d07ac5bc0259d442833ae49dcda47b))
* **ai:** quick create, the palette and message-to-task start where the person is ([092559e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/092559efa03c69fc40c9a8482c861c5ed975d8f3))
* **ai:** redesign the Team packs page ([db00946](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/db0094644d025d659bc3b328d2478ec7f21733f0))
* **ai:** redesign the Team packs page ([184d2fb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/184d2fb38d615ef66e45b1db76a3988f3e5da9af))
* **ai:** show why a planned view was not made in plain words ([c550781](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c550781834aa878f84f69358f33cdd697d78a550))
* **ai:** sign-up ends in Connect your AI, with a sign that the connection works ([392b32e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/392b32edcb04b8280fea868034e68dc382adf7ed))
* **ai:** split the agent settings page into tabs ([8db7b59](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8db7b59140121e4e52dc48c085ef807923c9d843))
* **ai:** split the agent settings page into tabs ([03358b1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/03358b154acdb52131e9827c17de79de69f2051b))
* **ai:** the Ask box plans with the server model ([bf259ef](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bf259ef091893b5b7a97dd3f404dfe32176b4562))
* **ai:** the Ask box plans with the server model ([7b8642e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7b8642e9a1f8417d54b79533aeca6eb558d07e07))
* **ai:** the generator's plan can add starter automations, switched off ([0acb48a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0acb48ad9ebbe850c7080d71c97bf7009e36f12e))
* **ai:** the generator's plan can add starter automations, switched off ([04a9692](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/04a9692adc0dd1016e5fc69d9282765936f73652))
* **ai:** the generator's plan names and sets up its views ([2ac1421](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2ac1421d22ed7889d0fc492678de9d8fe24370a3))
* **ai:** the generator's plan names and sets up its views ([991aee2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/991aee20b25f64b8afa99859f4777a35ebe7a5e2))
* **ai:** the generator's plan uses the shared plan card with part ticks ([6f3aaa9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6f3aaa9a60622ebf444d689084086de5739943a8))
* **ai:** the project guide answers where no guide is stored yet ([ed4d9bb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ed4d9bb877e4bbf38d4e92967e5ab7cd8123c91d))
* **ai:** the project guide answers where no guide is stored yet ([ed33bc2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ed33bc22e45c2da391477e935d973be34b95af69))
* **ai:** web screens for ai rights, agent approval and sharing ([10e11cd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/10e11cd51a1b094de6ff253ba15e034bf5664d75))
* **analytics:** optional Google Analytics from GA_MEASUREMENT_ID ([d66ca33](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d66ca3349c934aeb5b91ac1e286996a2575b9835))
* **analytics:** optional Google Analytics from GA_MEASUREMENT_ID ([95b98db](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/95b98db66df006005ee56af3cf210de31815c078))
* **api-tokens:** default lifetime, expiry notice and renew ([c8c934e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c8c934ea23a14ca379c62f9debec0446cdadd324))
* **app-connections:** own place in the main menu, read-only view and localised copy ([d90a3b8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d90a3b8f2e4c3f79ca668c623152860f8eb4a65b))
* **app:** the app can be installed and its shell opens offline ([687b099](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/687b099d8493113d46e1150911e0b03c5b721f93))
* **app:** the app can be installed and its shell opens offline ([43b02ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/43b02ba26cbad3f9ac4110ab3627352ced6390ff))
* ask in-chat approvals and thread sidebar, connector page and permissions ([a794381](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a794381e643f1988e26f3ee3326d500e18de0483))
* **ask:** project briefings and a grouped @ picker for projects, lists, tasks, docs and people ([1050d8a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1050d8a0c795b229e334731304bf9fe062bd31cd))
* **ask:** project briefings and a grouped @ picker for projects, lists, tasks, docs and people ([0415388](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/04153881524420b3ed5a1f083ba51c94df87791b))
* **auth:** fill in the demo account and add a one-click "Try the demo" button ([aaad0d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aaad0d932f7a8f555fde97b4f4e845f7de7de2f7))
* **auth:** fill in the demo account and add a one-click "Try the demo" button ([7b6a5ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7b6a5bad00fb16c1a07fbd8b3ed247471f289802))
* **auth:** workspace hint cookie and tracker sign-in round trip ([addd39f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/addd39fc8c5156ee727b3ad5073c5ede044cff11))
* **billing:** close the in-app billing on a hosted instance ([92f2a8c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/92f2a8cd2871820567611c3360ce833e8b68fff6))
* **chat:** alert people to new messages and show an unread count on Chat ([c2c6f05](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c2c6f056edf46e3be96f2e47df282529f74e6708))
* **chat:** alert people to new messages and show an unread count on Chat ([a8530b4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a8530b4bb2154a14ee3db9d857dee98aba1cc7e7))
* connector permissions and pages, ask in-chat approvals ([e2b8dc8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e2b8dc8bbba2d3d68184009f3b3fba149b484e56))
* **connectors:** 065 company OAuth app lookup, management and secrets guard ([0329f02](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0329f02d106000affa48e8ef4b3eba21ab9182a2))
* **connectors:** 066 - generic connect lifecycle and real resolveConnection ([1b14d20](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1b14d203ccb99b5450f531bb88eefef5bd5b3438))
* **connectors:** 067- end a departed member's connections on removal and a daily sweep ([71bf810](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/71bf810a3f040496b55e345fa4ccebe81692b889))
* **connectors:** 069:file every connector write as a proposal only its owner approves ([3173bc1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3173bc1c8d1206eede3df1e851ba217dc64d50a2))
* **connectors:** 071: add Google Calendar, Meet and Drive tools ([c28fd01](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c28fd01002407dd6042eac1124796317691a6255))
* **connectors:** 072 add member, admin and company-app connection screens ([5041e21](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5041e21ee4e809a96f81daadbd76004a76e702b8))
* **connectors:** 076- attachment picker (Drive/Dropbox) on the module ([25ed36f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/25ed36febd459b38027f4dac782f62ba7e877532))
* **connectors:** a person's Google connection, tokens by handle ([6e2f8ca](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6e2f8ca1cfa4cadc0aac0dab4a8b5a53ac2fa030))
* **connectors:** add connector data model and live-only unique indexes ([5d762f5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5d762f5061e844343589980a066df994a7aeb79d))
* **connectors:** add connector data model and live-only unique indexes ([839f866](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/839f866718c27581fcb39e56e127000e795d5890))
* **connectors:** add Google Calendar, Meet and Drive tools ([ef9cb15](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ef9cb158ae43682b7091d7fd00901617bb153060))
* **connectors:** add Inbox approval cards and quota settings screens ([8078ae0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8078ae0436bd1031781c93cc2a13460aca9e2518))
* **connectors:** add Inbox approval cards and quota settings screens (078) ([a4a033b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a4a033b76a62ebde8dc8185a2015dfca7ea8a321))
* **connectors:** add member, admin and company-app connection screens ([87fe63a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/87fe63a61e4ccb3b0c7d82dba96ecb907908a5ca))
* **connectors:** add new MCP connectors and a Your connectors page ([5d8e92e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5d8e92e72871eb8752faeead2a8770d3547d3c3c))
* **connectors:** add provider definition, registry and google provider ([#1735](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1735)) ([f181712](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f181712fb142318bceeccf7bb4def5e94b565f01))
* **connectors:** an agent run reads an allowed Slack channel, and the read marks the run ([e9578eb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e9578eb969c91038126247596347a6b3ac813f60))
* **connectors:** attachment picker (Drive/Dropbox) on the module ([02da987](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/02da987fed3075f42ae603104337789f350e7298))
* **connectors:** audit, count and limit every connector call ([8a0a228](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8a0a228b6cfd9e8a8f95873b53cd086c625637ff))
* **connectors:** build the Outlook connector on Microsoft Graph ([bac8791](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bac87914b83e49eaceae6b9654fd6bac2a14224e))
* **connectors:** company OAuth app lookup, management and secrets guard ([1584abc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1584abc1de5d89b96bc9255e56bad5c9328e892c))
* **connectors:** connectors v2 with app MCP servers, Ask, agent ticks and one Connectors screen ([914bab1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/914bab1002047d12a5f93d4311da21b451f4963d))
* **connectors:** custom MCP servers added by address, every tool reviewed ([9ed5d93](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9ed5d937515f83bd4f15fc9132b67adbab98e3eb))
* **connectors:** end a departed member's connections on removal and a daily sweep ([920855e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/920855e06388b06331ea7dce24d38cb2f2d969e2))
* **connectors:** end a departed member's Google connection ([d324442](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d324442e51cffbb46ba2f134e46d551249908050))
* **connectors:** file every connector write as a proposal only its owner approves ([f049eaf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f049eaf6e198bf8249a3a259567b4c3fa87ec455))
* **connectors:** four-level tool permission and live tool lists (task 115) ([939210e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/939210ee70a4b469bddf84a0f45123d72e46cf7a))
* **connectors:** generic connect lifecycle and real resolveConnection (task 066) ([2087018](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2087018dfa39f1a7b5e704561b2cfd7e85f9efcb))
* **connectors:** hosted instances sign in through one shared address ([2265374](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2265374be61ecec296935e6b1aae06e093a028cd))
* **connectors:** let the owner change emails and Meet access on the card ([572a130](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/572a1306afcf408ce80ffb3a924fa2caa48c170d))
* **connectors:** migrate Google Calendar connections onto the Google provider ([891661f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/891661f0e904d4072f125769b8714fef1b2569a2))
* **connectors:** migrate Google Calendar connections onto the Google provider ([95dff0b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/95dff0bd8de6abad96b301a6be069ba0de2c8da6))
* **connectors:** one Connectors screen under AI › Customize ([d05b5b8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d05b5b8a048432aa711481c38d3165771a8bad91))
* **connectors:** owners and admins look again at a tool an app changed ([48fd937](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/48fd937cf494f13833a8527314639a44498e6502))
* **connectors:** per-user connectors with app MCP servers, Ask, agent ticks and one Connectors screen ([f5cbb05](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f5cbb052c139329be13bff6c3b305be0f41aafcb))
* **connectors:** personal Slack OAuth provider; retire the workspace bot ([ca2dbc9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca2dbc955a4336d947d1166184b79ce773a0177c))
* **connectors:** personal Slack OAuth provider; retire the workspace bot (074) ([9dfe113](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9dfe11329e783b8f2761fa8490a557da9d3affd8))
* **connectors:** reach apps through their own MCP servers ([02cd81e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/02cd81e8f35cd2c33d046bfe604dc262abe020ca))
* **connectors:** reach Notion, GitHub and six more apps through their MCP servers ([6d4e2ea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6d4e2eace0e7425b9c241326b11021a0d53c779a))
* **connectors:** read and post ticks per Slack channel, and a summary skill to try it ([721a096](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/721a096a479c7fcd0f709ecc310a33c365658346))
* **connectors:** register connector read tools for agents and MCP ([3ef2e22](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3ef2e2217d2cf7b1779e18f45cc1998ddd7ee228))
* **connectors:** register connector read tools for agents and MCP ([55c9610](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/55c961005b049535f01b1716929b473204c308c1))
* **connectors:** role connect policy, connector page and ask which app (tasks 116-118) ([db255eb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/db255eb9a41f2a3dca1a2a356c47d7fe98d9b19e))
* **connectors:** show a member their own Google connection ([d673d95](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d673d9590ea670a57d9cc21c65757dae0d2dd501))
* **connectors:** show each app's official logo on the Connectors screen ([20cb41c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/20cb41c68d01a6729303cdb41b9e99e51158346f))
* **connectors:** sign in to apps that register themselves, or with a personal token ([643a77c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/643a77c5d77e0c2f30aa873bed8b4a2d3ac84dcf))
* **custom-fields:** a field can be deleted, and says first how many tasks hold a value ([b4a1f21](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b4a1f21642fea866ed10e9ae944cb73f52a5d6a5))
* **demo:** add a workspace-wide executive overview dashboard ([f9ff866](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f9ff8666301dbf5a767e7ad2b130a782c1875a78))
* **demo:** an industry demo for every company blueprint, named by industry ([55beb79](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/55beb7999e0e8881dc4fcb963d4089cb4f2ca9bd))
* **demo:** dispatcher, Company view and workflow runs in the industry demos ([29bfc0d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/29bfc0dab66403b9ca245b977c8604e0b14c9d3d))
* **demo:** industry demo companies with role agents, automations, routing and workflows ([149fb19](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/149fb192d94df5d99d92d6f0209ca0d613bf342f))
* **demo:** log real time through yesterday and fill out the dashboard ([09ba892](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/09ba892262390ae5721ed99d513efff50e17a834))
* **demo:** real time logs, richer dashboards, and an executive overview ([59c8c5c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/59c8c5cc12cbd50ec7fcc0f54316bdde9e11eebb))
* **deploy:** managed tenant stack template and one-command bring-up ([4bc24d7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4bc24d70aec9bb02059f80517d8d66c9e0af0260))
* **deploy:** route a managed instance's custom domain (cloud task 085) ([ca7f834](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca7f834120acd3031fc66e02de791b9340787af8))
* **deploy:** route a managed instance's custom domain (cloud task 085) ([ef997d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ef997d61573e532eec5844fe0e4a23ee91293f1f))
* **docker:** name containers, volumes and network after the compose project ([4aae260](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4aae2603a92fd555cbdf3ee3fae8f723cdf88648))
* **entitlements:** add the Plan & usage page, plan banner and suspended notice ([ae843d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ae843d6fc11afd766f728754b2024e37821a9b4e))
* **entitlements:** enforce the plan on the server ([0791d6d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0791d6de768c650dd818d2bc3a002de5c252c61c))
* **goals:** summarise a goal's progress on request ([3e3d836](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3e3d83642ea4b1ba8874b0ebd8ddbc1760b1a18d))
* **home:** the first thing on Home is what to do next ([30f0950](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/30f0950b395c4b0ab2c2afd846260e74b12b4321))
* **i18n:** label the five new blueprints and their teams ([69006dd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69006dd9f36c51ccbbbd219fcfc3a76811671a6f))
* **i18n:** words for a tag an agent asks to add ([be7eb95](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/be7eb95efc37b887bed4e3810dbd6a8ae9f4278a))
* **inbox:** a Needs your approval tab with the full proposal row ([97ee54b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97ee54bac45ce01cdcd1d98bfafe6e6674954224))
* **inbox:** an approved change offers a link to the project it made or changed ([bec74b5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bec74b5dcc52af9ff4da44cc2556a16a88457f21))
* **inbox:** offer always-do-this on an approval and list what stands in the project ([3480158](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/34801588d443bfd2252f69c69ce26c9e9c7c121a))
* **inbox:** preview rows for fields and views an agent wants to add ([335d732](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/335d7328908646e1f639318d9249757d260f9914))
* **inbox:** the preview card of a proposed automation, and why an undo left it ([cd25070](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cd250709e2f663f3fc21779b3efe2154e0f07077))
* **instance:** add HOSTING_MODE and a platform settings source ([aa7abda](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aa7abda286d1f01a5fc6f5838b859ee1a0a17883))
* **instance:** classify every setting and env variable for hosting ([269c053](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/269c05396973728e92764a6b4972c4e4986fc337))
* **instance:** close operator routes to a hosted owner and add restart ([4cef01e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4cef01e9502755104a8fcecf0e4be31b3e794fa8))
* **instance:** combine update checker with installation fingerprint ([9403d76](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9403d761a3651cbdcb2d08b0c0cf4251e7bd339c))
* **instance:** installation fingerprint with update channel and upgrade page redesign ([0caae96](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0caae96ac68b8295398c4c8bb985b3c58d989698))
* **instance:** installation fingerprint with update channel and upgrade page redesign ([cbb4a51](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cbb4a510909735724e12b8d24d0bb106133a6187))
* **instance:** settings an owner can fill in, grouped with setup steps ([c5a1f1e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c5a1f1e66f0c527e53869fe324bbcb871cf3265b))
* **instance:** settings an owner can fill in, grouped with setup steps ([016ddc2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/016ddc2f2c5d160368326dc19210095821d25592))
* **instance:** show a hosted owner what AlianHub Cloud runs ([b3948a3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b3948a3856ff63dd69ad45b27a6067915604a4bd))
* **integrations:** app connections, and GitHub pull requests linked to tasks ([1f10b75](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f10b756eb012298706e4ec71f0831d6209f9f3b))
* **integrations:** app connections, and GitHub pull requests linked to tasks ([17c8c29](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/17c8c295beba7883f1b48275fe4c6fdde3690c63))
* **integrations:** connect GitHub in one click through GitHub sign-in ([aba889d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aba889d013332e6d98d2d9d4ee364da051f74daa))
* **integrations:** connect GitHub in one click through GitHub sign-in ([6eaf60a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6eaf60a4d6bbd507deb1443d5c26b2a3fab674dd))
* **integrations:** each project picks its own GitHub repositories ([db959d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/db959d9205a4804f009fd47165d4292e239a3f33))
* **integrations:** each project picks its own GitHub repositories ([2b50d23](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2b50d23215675858a83333e207c8143231309de1))
* **integrations:** move the GitHub sync into Integrations, apart from Connectors (task 106) ([3b3d422](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3b3d42251da883492e470c098c0c6a02e8b69983))
* link previews with title, description and share image ([6a5e6a0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a5e6a08683d1570d85ba047e584b1dc22e60493))
* link previews with title, description and share image ([6558be7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6558be7743395ff5826f0069651a82d7264f5f7a))
* **list:** show configured task type icons ([4c220bf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4c220bfb46e5696fa9062b297e4486ad1bf76d84))
* **lists:** tell each person who may see a list or folder that it changed ([b0a99d0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b0a99d03e573c14d6433d856394ba28ce98134a7))
* **lists:** the tree, headers and list menu follow lists and folders changed elsewhere ([d684a1b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d684a1bacd876c7262ed04f5ffbc3fb8d3020e41))
* **list:** use a diamond shape for the status indicator ([c14ede2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c14ede2fa92dea81890c5666c082110b32298fc6))
* **mail:** send through Amazon SES or Resend, not only SMTP ([9474652](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9474652cdab16490313ee7fc2f6916f23f32b91f))
* **mail:** send through Amazon SES or Resend, not only SMTP ([73a0c8c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/73a0c8c5cb63721010f3e800ac3283a711b220ea))
* **managed:** add backup and restore scripts for tenant stacks ([21bf3fe](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/21bf3fe7c5e2baaab7b52c8cc8a743695b7bcf1c))
* **managed:** add backup and restore scripts for tenant stacks ([7c37203](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7c3720323c799ec16d2932a73ea1490224002000))
* **mcp:** a batch that names more than one task waits as one proposal ([9433943](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/94339435fedfdd4eb89f42f80c54a85e22e77df9))
* **mcp:** a connected agent adds fields and views, each approved first ([e61b2c2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e61b2c25deab210d59965b851e3e360597af9ea1))
* **mcp:** a connected agent can propose a new project with its setup ([005a9ea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/005a9eafb633dd3c9063cac6485277c4f3a925e6))
* **mcp:** a connected agent knows where the person is and makes a task from a message ([45ac383](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/45ac383383af66aa2acf5a4da3c6aa82d0f35d24))
* **mcp:** a saved view filters on the due date, and a link opens grouped or on my tasks ([380fdab](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/380fdabd3eeb2460c887c16db22b8ef0036b5e8f))
* **mcp:** a tool reads a task's GitHub pull request ([aa740f0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aa740f0bfb4e8da8389965cd292938b63c62bc08))
* **mcp:** a tool reads a task's GitHub pull request ([f967d11](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f967d110f0d7794f816219716e52bc29dc2a35b2))
* **mcp:** an agent can ask for a card on a dashboard its person owns ([c94ae8f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c94ae8f439452be9a08f2292e17acd9b821fc24e))
* **mcp:** an agent can ask for a copy of a project ([e056348](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e05634841e71adb3130a18831c03627f2585481e))
* **mcp:** an agent can ask for a folder, and for a list to run as a sprint ([5c6619e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c6619e5be8da1b621676ac0bd20f9e19e236fef))
* **mcp:** an agent can ask for a rollup or a formula field and read its number ([431646c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/431646c728e66a468fa0ba9d449774899470a833))
* **mcp:** an agent proposes an automation, an owner or admin approves it ([3580238](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/358023870dc599be534a767e8077d242dc160cdd))
* **mcp:** connect your own AI works out of the box: the AI tools are on by default ([bfb7996](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bfb79961080f3cade610cf1b97461615c1d439d6))
* **mcp:** create a project tag on approval, and search by tag, priority and field ([d8d0e0a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d8d0e0ab1cb18e85bed218f13d07413f468b6559))
* **mcp:** dates read as the person's days, and a tool lists saved views ([1d96b66](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1d96b6665abd622ff23ee7c37f8ef32bb0395b1d))
* **mcp:** fields.create carries the first values, as one approval ([41b6599](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/41b6599567af39b61564c1ecd8908d09ff9297d2))
* **mcp:** optional admin approval, taint off by default, self-service agent permissions ([eeec3f8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/eeec3f8a0058f1978161e5d30211dc0c47ffb1d4))
* **mcp:** optional admin approval, taint off by default, self-service agent permissions ([d7def20](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7def20751f0dae971312332d608a3a8744d9b9d))
* **mcp:** read day arguments in the person's zone and keep view names unique ([c04ae5a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c04ae5ac10f55ea37daf5e8886b0212486e7345f))
* **mcp:** read tools a connected agent lacked for the benchmark jobs ([52bbc51](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/52bbc510f8b0505f85bc3d2f210977d000db65b7))
* **mcp:** reading chat takes a scope of its own, given by name ([a7a1c26](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a7a1c26e5de81a576d7925fcfe5a736059fdafba))
* **mcp:** the ai tools and mcp oauth are on by default ([fca0409](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fca04097dd58522bbeb92bb9f196b81bba989035))
* **mcp:** the instructions say a close may wait for a person, and not to retry it ([606b7b0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/606b7b0600acd5e31bf00b094ec66d7913fa0a0e))
* **mcp:** tools to add a task to another list, take it out and search a list's rows ([1f7df1b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f7df1b76285b285868591c48d422aeef7f53d3e))
* **mcp:** upgraded installs keep the ai tools off, and taint routing is shown read-only ([184c091](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/184c0915e4d9f121c5c69e54aa82ec008aeed876))
* **onboarding:** a five-step setup card and a four-stop tour that never blocks the page ([777dfc6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/777dfc69e0ff5a07560cdf9bc56ae5de10388212))
* **packs:** a pack proposes its playbooks' fields and routes on its tag when a type is missing ([4c8830b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4c8830b11a203921c64414c64461abb7ddc4b31c))
* **packs:** a pack proposes its playbooks' fields and routes on its tag when a type is missing ([25e1efb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/25e1efbadcc873512687602db3ed685104836555))
* **platform:** owner activation, portal sign-in and hosted banners ([52cea39](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/52cea39fd41cb1eba09fd3f95aa5b9b34cad828a))
* **platform:** platform API on hosted instances ([9040949](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/904094925c2ae633a6c97b028b1c9876e4c29be7))
* **plugins:** add App Marketplace with plugin architecture ([7058361](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7058361244f060f7cc0409c0ee8b008ed19002ca))
* **plugins:** add App Marketplace with plugin architecture and PDF Tools ([d250c53](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d250c53b7e17401bab0f0022740f9ca33f2cd7c1))
* **plugins:** add dynamic UI injection for WordPress-style plugin system ([123e2bc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/123e2bc2cd1ea7416205d4e581076e92ecabf878))
* **plugins:** add PDF Tools — first real marketplace plugin ([f92c7e7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f92c7e79d383375fb01929c9be3e22998eb2f322))
* **plugins:** add PDF Tools to sidebar with new icon and updated details ([0af94b4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0af94b4ca684f1e580fdd0f7c476b0e3b2e82292))
* **plugins:** add pin/unpin toggle for sidebar plugin placement ([d2c708e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d2c708ef992f22e17ec9a57e9f963126a1c85f8f))
* **plugins:** add PluginIcon component with size/color system ([24eba55](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/24eba5539c1b6fab7064649d280153b336df3e74))
* **plugins:** add standalone app support, event hooks, and plugin injection architecture ([aa8b37e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aa8b37e2eca00324ef91e2f1b2ba98167dfb5027))
* **plugins:** pin PDF Tools on main sidebar rail ([d184c28](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d184c28b471c59b1c64c3c1d7efddd9cc49b1bf8))
* **projects:** a limits card for agents and the count of agents at work in the header ([c1fcaaa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c1fcaaa994bd99016a7acc657e245a1e407ddc3d))
* **projects:** a project made or changed elsewhere shows without a reload ([930677c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/930677c453fb5671287af02baccc133b0457de3c))
* **projects:** open, archived and closed tabs; restore returns the exact previous state ([d7ecdc5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7ecdc5f2fa893cc6373a84706eada096a591e3f))
* **projects:** open, archived and closed tabs; restore returns the exact previous state ([d49a6fa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d49a6fa33fa94427b84f8fb541d8ee891b374dad))
* **projects:** search the project tree sidebar ([f244b04](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f244b04c237fdccc48d6b93665df1c9769d96438))
* **projects:** search the projects list by name or code ([fd97db3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fd97db3d7e410e0a375477b95d4efbde2f25fb33))
* **projects:** search the projects list by name or code ([845cfd5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/845cfd5f2d94b9d3a712282b6baa3540280bb6d3))
* **projects:** tell the people who may open a project that it was made or saved ([c2bbd1a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c2bbd1a175b5cbeed7ab74649b7c1d3e08160eea))
* **projects:** the project manager card and what it found ([6e99383](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6e99383707fac5cd9967394b253858253dca3eb7))
* **reports:** pick a whole team in the People filter ([bbc7a78](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bbc7a78ebb830848fc81e7a9c1d76d2f8920a041))
* **reports:** pick a whole team in the People filter ([8171b06](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8171b0680d5ef715f9efa4c5e454a2d4e7025e76))
* **scripts:** record the product demo and how-to videos ([7b69651](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7b69651c9df7b23ab1c2b1bedcbf209cc06165e8))
* **scripts:** record the product demo and how-to videos ([346c21e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/346c21e7206f126cbcd69159a735044d1861e16e))
* **settings:** add Install app option to My settings ([67b29d2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/67b29d2794434afba8d3b8c286213d8ea5c67d25))
* **settings:** add Install app option to My settings ([f70c5c2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f70c5c285931855d5bb6bc9623230209264584a2))
* **settings:** show phone install steps for iOS and Firefox on Android ([ca31412](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca314126ec7b67f75a4d7c557e67cdb5420598af))
* **setup:** a plan can hold automations and first tasks, each made as its own action ([d313b6d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d313b6d45f24ef011391ee778f3a6b53a65fc24b))
* **setup:** approving a plan makes only the parts the person kept ([2486d07](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2486d0758636087379dc2fe037116337288f033a))
* **setup:** close the setup wizard on a hosted instance ([3d6b531](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3d6b5312a9a906b3a685d4e5fc4bde0df9aa4c56))
* **setup:** show folders, deep subtasks, fields, a doc and a goal in the sample project ([3665915](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3665915798744b2221c8cd0ad8a5eb28d9252340))
* **setup:** untick single parts of a plan on its preview card ([7374d43](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7374d43da1d7edac4be237975278b5f07b6ad18b))
* **shell:** a simple mode with five places and a switch to the full menu ([fd6aeb7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fd6aeb7ca84414dd9427464f5ffd3310790303d1))
* **shell:** link the source code of the running build ([05d1ccb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/05d1ccbdd3cf32b0ac6d9c2d0d5b157f229dbaba))
* show a connected agent's direct change in the web app, with Undo ([060e065](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/060e0655512a4361abece3556cfa3153f8c01d93))
* **storage:** add storage:migrate --to-prefix ([69baf0e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69baf0e70297f9cf6110dcd1f9eca7dda75fef64))
* **storage:** one layout, client factory and store for every S3 call ([8cae59c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8cae59c4a6fb53e3b9d6121bb707dedaa7e6d6de))
* **storage:** provider-neutral S3 settings with Wasabi fallbacks ([1e1a4b1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1e1a4b1137a0ac0816abdfa6bcc965868a8d6362))
* **storage:** reconcile usage nightly and empty a deleted workspace ([558e334](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/558e334a83f3c0fddb213aaa66d08f5823deb1e1))
* **table:** group totals row under number and money columns ([ea66c48](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ea66c48537d26d3337c55d76709059a2dbe046f7))
* **tasks:** an edit shows at once and returns when the server refuses it ([b300f75](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b300f75a2051fd026a7bb9af218590c158b56149))
* **tasks:** flag a task with a reason, Jira-style ([b22bd25](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b22bd257aa9275615391b183629ba668739d0281))
* **tasks:** flag a task with a reason, Jira-style ([6c713e9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6c713e92dfa057d357fa7c0c865eb9426257c77c)), closes [#1849](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1849)
* **tasks:** open tasks in a new tab with middle click ([#1876](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1876)) ([1669723](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1669723b65e0cdb984322094af7ac8cb680fdcaa))
* **tasks:** rows from other projects in a list, and a task's lists in Everything and search ([cc3893b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cc3893b8f632d8a0c78fe8a62abd33b143661d90))
* **tasks:** stop pre-assigning the creator on new tasks ([a14900d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a14900d146c4be1b1a428e851ca3a5d0a9c4c061))
* **tasks:** the List, the Board and the task panel follow an edit at once ([6230fce](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6230fce47021b05b81a77260058f61569f3c4ec2))
* **telemetry:** add installation fingerprint and anonymous telemetry ([6a86d3f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a86d3f553ffa9f069d8c163a3b4f18d7566b28f))
* **telemetry:** add startup ping, registry README and lastSeen index ([0d219ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0d219ba3246f5ac1a172104f06818f604062ad2d))
* the eighteenth batch, merged as one: scoping tests, tokens, a lighter first load, project copies ([eb1f6a5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/eb1f6a5c94e4fe6cb218a07c378f4c2e81c640ef))
* the eighth batch, merged as one: fields and views by proposal, and the work queue ([69a9a70](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69a9a70be1e4496a060f5c1c4a670d37edd89a07))
* the eleventh batch, merged as one: several agents at once, create where you are, plain words ([5a876ff](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5a876ff77088edfae60bfe2a5db039cf1b54d9b6))
* the fifteenth batch, merged as one: plain words, empty screens, a count on agent changes ([5f2969c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5f2969c00dcb2f12722f88f56d95a6438d596ceb))
* the fifth batch, merged as one: 046 fixes and the first 047 slices ([e015cf2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e015cf26046245f74c267fef83972ba4e0486eca))
* the fourth task 046 batch, merged as one ([8ad3e51](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8ad3e511474b67005a3d572711e259a057ac57d2))
* the MCP server teaches the product and links to a screen ([a0b33cf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a0b33cfc9865507606140453b7d5124215695017))
* the nineteenth batch, merged as one: projects follow live, computed fields, dashboard cards by proposal, settings colours ([33b46e9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33b46e9bb9e05e26139a34563d259d697912fc28))
* the ninth batch, merged as one: standing approvals and plain words ([101139b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/101139baabe0fb51633cb7a6041b8f60c18c01f7))
* the seventh batch, merged as one: the sample project and Home's next step ([5739811](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5739811d151030bf5998f38095f05da204196dae))
* the sixteenth batch, merged as one: folders and sprints by proposal, tokens, sweep fixes ([18a2bac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/18a2bacf7c8c9255e5263041e90835258211e598))
* the sixth batch, merged as one: findings, connect your AI and intent create ([c725bf4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c725bf4d89cf70f31f4cfc279f694391df1c02ae))
* the tenth batch, merged as one: agent work in view, the agent as a member, panel fixes ([362f49e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/362f49efac081112904c82965d3713cd7c3546c6))
* the third task 046 batch, merged as one ([2cba5e9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2cba5e9581619b3f93257b01a626f0af3a0f533d))
* the thirteenth batch, merged as one: wide changes wait, read tools, a project by proposal ([97b23a6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97b23a60836d85bf24567b1d1d9c2c0f6103022d))
* the twelfth batch, merged as one: project setup and automations by proposal, sweep fixes ([5a5e645](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5a5e645787cd64b23209fb46a4960f5d63f687c6))
* the twenty-fifth batch, merged as one: group by who is working, plain words, colours ([9d8b16c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9d8b16ce9f059158586cd77f0a37e561a0c0cbbc))
* the twenty-first batch, merged as one: setup plan parts, agent tokens, live updates, sweep fixes ([41c8f00](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/41c8f00442630dc708c0f791485f2c01cc4e581b))
* the twenty-sixth batch, merged as one: plan parts, your AI in chat, sweep fixes ([0e20b44](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0e20b4475886d5992170fde64a3666590ca6d0ae))
* **timesheet:** move the project, tracker, approvals and variance reports onto the shared layout ([a14bd35](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a14bd350e004df2500ff010a8e93a908f3546023))
* **timesheet:** narrow report filter options by the chosen people with any or all ([3cc9bdf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3cc9bdf1ae4a0cebbba6d8dccb610571a204a93d))
* **timesheet:** one layout, deep filters and export on every Time report ([f81c08a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f81c08aaa57264adec4d9913c3f3275f637285cc))
* **timesheet:** shared report toolbar, filter bar and export for Mine and Workload ([03319b1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/03319b1703657d99ccc18266b7c064db534d2b81))
* **tracker:** answer the desktop tracker's handshake and describe its card ([7b7cbb0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7b7cbb09bfb2cc7dfa44ea5f815c7f19118661f6))
* **tracker:** connect the desktop tracker to any workspace ([cc42907](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cc42907fbd142b43cab2c11cdf9b1ba25bf10020))
* **tracker:** desktop tracker access by role, with seats only on plans that limit them ([c954e81](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c954e811fec23b000f6cde369da425ac6be923ff))
* **tracker:** desktop tracker access by role, with seats only on plans that limit them ([8f069c7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8f069c723b8fcb0f73055cf278300c76a9b5fd0d))
* **tracker:** redesign Settings &gt; Time tracking as plain cards ([92d7749](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/92d77496755384b494bf35cdd1f4e6cf6e0b0e27))
* **tracker:** redesign Settings &gt; Time tracking as plain cards ([bfd354a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bfd354a7ae0336061a2dfd14ab059439e3b05ac1))
* **tracker:** show the desktop app card in Settings &gt; Time tracking ([a522e51](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a522e51e44d672d11709e0734e6dae4abe811a8b))
* **tracker:** sign in without typing the workspace ([d78e7d5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d78e7d52695babedc4d8892fb932532012b89bcc))
* **tracker:** sign in without typing the workspace ([25c385c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/25c385c259fa4476b4986ef73f2a661d19afb477))
* **ui:** empty screens say what they are for and offer the next step ([0028d48](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0028d48add5d1c0a38f0a837d9f231c2fb6cf61c))
* **views:** group tasks by who is working in the list, the table and the board ([0666288](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0666288bc59973317cde8fee0778e854783f9501))
* **workload:** cells show the hours, tasks move from the side panel ([e449805](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e44980522ba73f94aa3653282506c02ce3ba001d))
* **workload:** cells show the hours, tasks move from the side panel ([9c181b1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9c181b18b7fbf0e5e4a8704f650da7c5ffe662f4))
* **workspaces:** create a workspace from inside the app ([62fcb90](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/62fcb90252a555e0b63877169fd529b274b2620c))
* **workspaces:** create a workspace from inside the app ([6d98674](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6d98674ea4db29382a721d9f97fa57ae02b4651b))


### 🐛 Bug Fixes

* a missing currency or owner no longer stops a project, a goal or a time entry ([47ffa33](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/47ffa331e9fbc1f0724afa61b45551ab146b6b85))
* a new task starts in the first status when no opening one is marked ([d0d440b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d0d440bcf3ada5fd0b08bd1b330bfaf8c2370ac9))
* a side batch, merged as one: workspace rows, small bug fixes, tests and the first-hour guide ([ba311e0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ba311e027914523589448ca0c1a2ba80a23ed471))
* **a11y:** name the settings switches and selects, company name contrast, allow-list the rest ([1f48b56](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f48b569c5a9a23f5ae59869d08d492bdd358ef5))
* **a11y:** notification rows, teaser hint and weekend timesheet contrast ([596bc28](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/596bc280f77532033e46276b69cbf14f302a0297))
* **a11y:** quiet hours and skills hint contrast; wait out the added-view toast ([461c32a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/461c32a0e70e94660e212313771f69541215e02a))
* **a11y:** settings content scrolls from the keyboard; report more findings per screen ([1aabbf5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1aabbf5e29e3f1635382e90b8d5b61bbe12fd8c3))
* **access:** a decision is made by a person who may make the change ([e0111e1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e0111e1a96d5a5576697c56d37ce4d408b9a184d))
* **access:** a live update carries what the person could read, and query rules come from one list ([ddc591f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ddc591f22f7cbfd05aa43c7f77252935606c2478))
* **access:** a thing read by its id answers only to a person who can open it ([dc32db6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dc32db6232df506a4eaa6f62741027a6ca0d44be))
* **access:** a time entry stays in its own place; inbox counts settle on the person's own read ([f0690e6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f0690e65158d6d790930525f32dfd85644943a91))
* **access:** account reads are recorded under the account security key ([db6bcaf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/db6bcaf44753d2bb09f6781c2b15743a0defeddf))
* **access:** an approval is applied or refused, never half done ([e4647dd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e4647dd807b886e0f09d40669165dbd3ec282213))
* **access:** limits and personal settings are decided on the server, for the signed-in person ([483fce4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/483fce4181c806079eb777bf231bb6c36126b62b))
* **access:** own time entries, inbox makers, client view and webhook reads follow the review ([0ea6f02](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0ea6f02b7310e0f01b6fed2d9238e4a329545c15))
* **access:** people named in a write are members, and account routes need a session ([1d82842](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1d82842ee6eb77de6f708e9ca7af05511e3bbc0c))
* **access:** reader rows are read through indexes, and an email inbox says when it no longer files ([1491020](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1491020817ce687b8044796db94b2c60af8f91bc))
* **access:** rows a person reads are judged by where the task is today ([4c48eb6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4c48eb69bbf323b3d78ae69b81d7fa521f7a2e39))
* **access:** the twenty-fourth batch: a thing read by its id answers to those who can open it ([001d9c3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/001d9c3fa7462e8c98e451fc925fa3375c495b4e))
* **access:** writes are built from known fields and name only people who can open the thing ([f7e1649](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f7e1649de42cb36fec1b922f2abd4875ff0e4a6d))
* **agents:** a batch takes the step names an mcp client lists ([2216b9b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2216b9b122eb724823c85fe4afbba8b30a65954a))
* **agents:** a broken role playbook is skipped and logged, not fatal ([0fa74a7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0fa74a7335f810e488c64ccdd7a26905eb386dce))
* **agents:** a change an agent token makes on the web runs under the agent's mark ([ca30958](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca3095821a1d661a587cc55d7e36ae95bf863826))
* **agents:** a change to the company's details is recorded under one name ([5200f89](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5200f89022905185345b559eb9e2a423c8b693a2))
* **agents:** a claimed role item shows its held mark with the manager off ([95b482a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/95b482a90301567847109bb30d386404294b214f))
* **agents:** a comment result without mention ids announces no mentions ([47fe98b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/47fe98b001f76d4dd7a3010475da3aee2f1332ea))
* **agents:** a failed or slow model guess sends the task to needs routing ([b38f6da](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b38f6dacac1b1a2e4e9f777aaac5c7523ef38108))
* **agents:** a guest makes no standing approval, and the agent is told what a decline means ([1cb51b4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1cb51b40f1b5ff20227bfd967a41b856e33b0749))
* **agents:** a model guess is only ever a suggestion, its reason shown as plain text ([0d7d38a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0d7d38ada3d18a61a4fe776e3e121d503d8badc3))
* **agents:** a pause, a batch and an approval hold in every case ([707540a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/707540a4b63d04dcac1f00834825ff5e60342f07))
* **agents:** a paused project says so, and the sidebar catches up after a hidden tab ([60bdc43](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/60bdc43834b3c8c5d400959cbed0c1ba0ab04b66))
* **agents:** a plan's card marks each part by the reader's rights and keeps the rest waiting ([367f89b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/367f89b220f6b6926e8e9ab124100023ac0e1f54))
* **agents:** a project's agent settings and a proposal's decision each have one road ([de28bf2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/de28bf2448a873ec024931dd115b4c88344f48cf))
* **agents:** a project's agent settings and a proposal's decision each have one road ([3efd337](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3efd337109db574f95141f41140f212b70e964ff))
* **agents:** a proposal's title, reason and agent name are real words or empty ([d642eb8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d642eb80b3ae47ca87e057fc46124e6f78957216))
* **agents:** a proposeOnly change in a paused project is refused as a pause ([0795b13](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0795b13c78c9e87d60b81034881851a57cbf94da))
* **agents:** a question for your own ai follows its message, its switch and its connection ([32e156b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/32e156bfe6f50b79bf57f8cc6062ea7e2a5a6bb4))
* **agents:** a queued agent run keeps the limits of whoever started it ([39af0bd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/39af0bd7e5811a18ac4428d50f07c02f766721da))
* **agents:** a role's routed tasks reach its queue, filtered by role ([1b0008b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1b0008b9e48004681468dfa55a58b4a10913f290))
* **agents:** a supervisor with no name is named through i18n ([e13e3f6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e13e3f6337a0e849916c88595fb72451a4e2f0ea))
* **agents:** a team pack widens only the agents it made ([fc1b182](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fc1b182a46db727ac5858d8718f3aa8bb8f58ba7))
* **agents:** a team pack writes all its projects or none, undo stays inside the pack ([3da2d1e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3da2d1e05819995031d7bb5909181525c617182a))
* **agents:** a value for one of several same-named fields is asked, not guessed ([23f159f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/23f159f478a64bfcee50559684dcb8cc154d38d0))
* **agents:** a value only a text field takes does not pick it over a typed field of the same name ([ac9c74f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ac9c74fd79dcfc636c49b566e0ecb6b205f49700))
* **agents:** a view approved elsewhere shows in the open project at once ([995a36c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/995a36cdebd1285282e91fc09c2ecbc058a91b08))
* **agents:** a view approved elsewhere shows in the open project at once ([9bab5bd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9bab5bde7d24f73af4d9ce1448a6656c56944edb))
* **agents:** a workflow run and an upload ask the same rules as any other change by an agent ([9ad2ecf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9ad2ecfe05ba5d10421e7c05c3b9242febae3c39))
* **agents:** agency roles get unique slugs, names and hyphenated teams ([b711a71](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b711a718563c5cd54d02e99b31bda2b309062872))
* **agents:** agent drafts, task changes and room pings follow the routes beside them ([99d5beb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/99d5beb3a36d039aef930e5c978264947987a3bb))
* **agents:** an agent token starts runs, files proposals and searches inside what its person opens ([da8c1d2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/da8c1d2dbbcfdc448000c5a9ed555c64114d77cc))
* **agents:** an agent's date change moves the tasks waiting on it, as the gantt does ([e889081](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e88908105eab969950c0b4dd667bffbb05152981))
* **agents:** an agent's role is kept in its versions ([ee26368](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ee26368961bf8e46ca69a1761449898359bb7886))
* **agents:** an approved subtask is made, and an approval that made nothing says so ([879a1b8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/879a1b8b689750da816ebf89801645bd27f46e96))
* **agents:** an approved subtask is made, and an approval that made nothing says so ([9c6d6e3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9c6d6e32b490dde4e008118e6f0b7ce6eed9ab9e))
* **agents:** an edited role playbook reaches every instance within a minute ([83eb8e2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/83eb8e2a555cc01f323410bbf9d58ae68e3bc6bb))
* **agents:** an open task stops offering the hand-over when the project's switch goes off ([0b3d0cd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0b3d0cdecdbf0c2fc26a121f5eeac99e6628ad09))
* **agents:** check a role claim and a re-route against the row as written ([8c0abac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8c0abac9fbc54abac8babc0b4d2b1053c2661def))
* **agents:** construction roles get a team and a project planner slug of their own ([150a9fb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/150a9fb19adb24085aa7cd8db0c91d5a0f418989))
* **agents:** doc writes by an agent token go by the registry, a created doc is a draft ([bcb9474](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bcb94740005cc2ea3683818ab1a72c0f02081727))
* **agents:** drop the clear of an agents cache key nothing reads ([dce2cbe](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dce2cbe90628cf85e6fb2300242fa1337edd04db))
* **agents:** each role keeps its own queue claim on a shared connection ([03e7bb7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/03e7bb7315db51716178c6d4d081de26aaeccc23))
* **agents:** each role keeps its own queue claim on a shared connection ([69fc8bc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69fc8bc7106dac4afd0174f7ad0593261829fceb))
* **agents:** education roles name their team in lower-case hyphenated words ([99e24e0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/99e24e0bbcfbbbd8c8a115d98def8abe2886df5f))
* **agents:** every routed role takes its work from the queue and marks its optional tools ([8ab3563](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8ab35630b4cfd5aad818984768b7694000f0028b))
* **agents:** give a pack's agents their role's playbook tools, queue tools included ([3a5d2ae](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3a5d2ae8c552db99e7fdcaa6b5a2c690976f0a93))
* **agents:** held marks read the claims once, role rows included ([d77280a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d77280a9c47f40223532e77924e747d07f4375be))
* **agents:** hold role claims to routed items and drop them on re-route ([d78c5e6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d78c5e61a1d79449c1f520fb376907a5625d59dd))
* **agents:** keep running or edited pack agents on undo, drop unused role skills, audit each agent ([2202ff6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2202ff69730fe61f2a821136fd7dea7c4721111b))
* **agents:** keep the runnable agent shape and list the Workspace Guide route ([5779b8d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5779b8d7f8bac0ad69575a86f84325e626c9da50))
* **agents:** label the agent created audit event on screen ([7e35137](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7e351378d94a06f243cedad71a8fa4f90b533dc4))
* **agents:** let only an agent manager create or remove agents through a pack ([ba8101a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ba8101a89f7fe1e4a41d72e96f6531b1746166f8))
* **agents:** match a pack's tag approval by every stored form of its project id ([acae72b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/acae72b8f4a01771a1e786ff7fc879817a77962f))
* **agents:** offer a role when a few of its tools are missing, and say which ([f453b5a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f453b5ae9847873fa1a3995d58dcf6e10583d699))
* **agents:** only a batch that waits as one proposal takes fifty changes ([e9ceeea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e9ceeea80fe55ea6dd479be4ac4ab4d082363f02))
* **agents:** only the connection's person or an admin approves always; home counts own approvals ([211691f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/211691fc95b13c6968f5493e7393640abc43eaaf))
* **agents:** only the connection's person or an admin approves always; home counts own approvals ([72a73ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/72a73ac80d8f9249cc116f0f5fcdd1d7eb2c5b5e))
* **agents:** pin the triage cursor ids as an agent setting and word triage in plain terms ([c5c09c2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c5c09c27794aab5c41fa02d9af069edb37f2857c))
* **agents:** place agent replies as the comment route does, page doc versions ([5c86353](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c86353df2f4c6cc86557474c194e16637a57707))
* **agents:** plan a whole team pack before writing, and take back what was written if a step fails ([e2b115d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e2b115d7b1cd42823c1f7f2353ba756b2f47f52b))
* **agents:** point every blueprint role at a written playbook and flag the rest ([d1ad320](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d1ad320d0ac612e2117cdfd5d4698a20b3af50ee))
* **agents:** professional services roles get a team and slugs no other blueprint uses ([615b942](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/615b9428d5d540da20b02d2efbe237970794da27))
* **agents:** project and workspace settings are a person's on every route ([14c2319](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/14c23193b9fed7479383e139982b50dcaf092bf6))
* **agents:** reuse and widen a role's overlapping agent, read every one, one pack change at a time ([b8e5a01](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b8e5a014a6192b4d36917c6ca7cd5e1d75db837d))
* **agents:** roles take routed work from their queue and are offered when a few tools are missing ([d2a4bdd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d2a4bdde8f42ba225461e4b9823ba80df450040b))
* **agents:** routing rules offer the company's priorities as tasks store them ([fc84a5f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fc84a5fcf719d79a1a8cdbd8a477101ee4eb5b20))
* **agents:** say a starter rule waits for its proposed tag, and add it on the next apply ([2db4f07](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2db4f074c282567ce8b89da987aa8dc67c292d3f))
* **agents:** say only you were not notified when you name yourself ([ff6a149](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ff6a149d08509547aa8ee347979e1131dad627a2))
* **agents:** show an outside app with its host and an app mark wherever it is named ([9d9abc2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9d9abc2a76a2ccade4459877478072b67d6af6a3))
* **agents:** show me a list grouped by a field by its name, or the one view to save ([fc8675b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fc8675bc1567594c79cea7f234cc9551dd6de0bd))
* **agents:** start a pack's agents paused, with no mention trigger, and say so ([eb1ed5e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/eb1ed5e49cb8adb13dfe5924823752ed4e8ef169))
* **agents:** store roles get distinct names, hyphenated teams, no timed reminder ([a0bd1da](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a0bd1da95c031c77af84b28f9e681e6e0b9b613b))
* **agents:** tell a proposal and a new doc to who may see them; name an app by its approved name ([258e568](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/258e5684a5988769e94f36033fefe6b621780d28))
* **agents:** the Approvals page offers no Approve on a proposal locked for the reader ([47bb1f2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/47bb1f2b2647f764ec4d6a1c43d039dcd070f9ba))
* **agents:** the company view reads again after a switch of company ([3488bc9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3488bc931d6074916d0397cd3fc315560629d653))
* **agents:** the dispatcher card framed, IT company named, the accepter shown, a role sees its queue ([1301cf0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1301cf04470e9ea411a53ff6f3b11960be767637))
* **agents:** the dispatcher leaves done tasks alone and leaves decisions to leads ([6039ef6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6039ef6d804f439145ef7feff79750ca669d583f))
* **agents:** the flow board counts a backlog past the rows it lists ([6a5db38](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a5db3840a6460496bbb03ea07e24637102cbc0a))
* **agents:** the inbox and the docs list read again when a proposal or a doc arrives ([ede7555](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ede7555333b023a09688ff6fb57f80fa7effe4a2))
* **agents:** the Inbox queue shows one waiting change through its card ([9d556fc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9d556fc7b21fb3bfcc65853e85cce7660bc08117))
* **agents:** the project's rule for agents is asked on every road ([9912617](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9912617349c1ab47fcb2b3fbc9a3a7afdc4b4fb9))
* **agents:** the reply notice is loaded when a reply is sent, not with the agent actions ([d7a0a29](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7a0a294f925da5b8f4940e938df27077c9a4d51))
* **agents:** the role playbook editor hides itself while role playbooks are off ([2028108](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/20281084590bb784f0a0d924a135aed7dc08d72f))
* **agents:** the roles list answers someone outside the members with no role ([f5a37d8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f5a37d8b5f5316ec3971dd154269364638c164b5))
* **agents:** the team pack picker offers only projects the person may change, up to 50 ([9f7bca6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9f7bca648f9a16f0b9b360a7ca6e178d534db41b))
* **agents:** the thirtieth batch: AI-1 run fixes, live Inbox and Docs, an app named with its host ([4267234](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4267234925d232f5f240f4bb53795b175310a0eb))
* **agents:** the twenty-eighth batch: agent web changes named and counted, plan parts on Home ([d9218c5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d9218c5f12870c2e19a83b46ef557875be3ab1f6))
* **agents:** the Workspace Guide answers directly, keeps its limits and is made once ([592ed96](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/592ed96e756cc9160fea5b474e48e14c651b4ab7))
* **agents:** the workspace's agent settings save the same way as a project's ([970087e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/970087ed0721a9394f1eef49e0f1a554b6c4abfb))
* **agents:** triage never pays twice for a batch and caps daily spend without a budget ([8ced0e4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8ced0e4ba147ed005d22711e63960ef202159b07))
* **agents:** trim narrating comments, translate the role separator, drop an inline style ([2a18645](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2a186457186b47f45f6349412dbee9cb9ac60d66))
* **agents:** undo a team pack from what the server recorded, never from the client's lists ([413df8a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/413df8a29f0524d42fcb14f7f7fd8a87eb1a2f93))
* **agents:** undoing an agent's list or doc comment asks the web app's delete rule ([f363088](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f3630887b6000c37da08cd11f0cf1234fd4c5040))
* **agents:** waiting tasks follow their own project's rules, the card and the undo say what moves ([1baa723](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1baa7235c1a9a4a795d29b5cddfa822e01250568))
* **agents:** web comment depth from the mark; only a token's request is marked ([b25829f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b25829fad3f7830fa8d95cf29f94a7b2f37ec4a7))
* **agents:** what a plan leaves for later stands on its own, and is undone with its approval ([d52bcda](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d52bcdaff9a3e666adf07329c9536ef9916e1bbd))
* **agents:** what an agent may do is set by a person signed in ([7365320](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7365320462f26df8a887809ea144638b6c978e1d))
* **agents:** what an agent proposes over MCP it also proposes on the web routes ([49c74a4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49c74a41d7f0921aa368db75ad5d3f9fcfa2f5db))
* **ai:** a plan claim has an owner token and a renewed lease; tasks keep is a required list ([8df99ef](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8df99ef4385b564d3611883676a54b7e3ed7ac72))
* **ai:** a proposal filed with no title is named by its own change ([5a17bb7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5a17bb79c2964bb10cc2f15f3f4d000683d4b36e))
* **ai:** ask plan sends the sentence as the request and words skipped steps by code ([60ad4dc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/60ad4dce2bdf613e0b4bd2aeeed56b31fe4b7c4f))
* **ai:** cache budget limits for a minute and check the pinned model's price ([85cf140](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/85cf1403178e5ac63a4a631f22985d094f84e3c2))
* **ai:** every server-key call counts toward the budget, and a failed read refuses ([054726f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/054726fe38f612d7aefc1f009b6b2da216f2c4b8))
* **ai:** every server-key call counts toward the budget, and a failed read refuses ([0f5fafe](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0f5fafe54ee9a50e55022a9997adc7964b6130d8))
* **ai:** hand the fetched team packs to the blueprint picker ([e5b7fd8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e5b7fd8826ac3cd2c18ac18e16e2e69244429d08))
* **ai:** hide the team set-up link while the dispatcher is off ([4815f41](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4815f41db428c844c1746de1f30cf8ea664d3c7c))
* **ai:** keep the ai row flags in the rules schema and give new guests a migrated guest's ai ([dabf3dc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dabf3dce5dc9cc818ae151426bc6ed69ede828b7))
* **ai:** mark left-out parts in the generator's list editor and count only kept parts ([a83f673](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a83f6737fba1ac621052ebd5dd217784f64282fd))
* **ai:** raise view reason codes at the source and tidy the generator's views ([7801058](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7801058f502ca5b582b4dd30beff23654974a944))
* **ai:** scope the project search width so it does not depend on stylesheet order ([f40edd3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f40edd34bf4c603b540314da141087500526e19d))
* **ai:** show team labels in the company org chart ([7fa50e7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7fa50e7ab9aaaf1234e834dca91fa380296b2015))
* **ai:** show what each starter automation will do and drop the ones a person cannot make ([acb9c13](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/acb9c1363cfc9e85cf2e047206ea6ae345ca9688))
* **ai:** size the project search box with two classes ([f214ee4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f214ee43c9fb1cba2538b074abff0eb1d580a9bc))
* **ai:** talk to text takes audio files only ([682463b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/682463b1a183137052070f41fdaf9fcfd952c63e))
* **ai:** the budget holds every AI call whenever a budget is set ([a5298c8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a5298c84189859f966a29e966b228ad902be5c05))
* **ai:** the Connect your AI hint stays quiet where no router can answer ([14385ec](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/14385ec23b6c489b4ac8e664dfd184e958e04fda))
* **ai:** the generator checks create rights and builds the plan it proposed ([827af85](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/827af857375dc4a0c70fd22cfa784588bce7b079))
* **ai:** the generator checks create rights and builds the plan it proposed ([3968b93](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3968b93e501421f1b82fc0f13379444cf25d568b))
* **ai:** the generator's stored plans are claimed briefly, used once and never evicted mid-build ([d21e3f5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d21e3f51726c4a176746c396511a4f27baa5aef3))
* **ai:** the generator's stored plans are claimed briefly, used once and never evicted mid-build ([a6e438d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a6e438d5dd6b90e8652753e9e67a6e904b3d1e32))
* **ai:** the not connected yet line has a waiting icon where the gap was ([b0da7fb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b0da7fbade16b604422db38568bc5d04d9e2ac69))
* **ai:** the project guide skips a run with no person to read as ([de9c8ed](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/de9c8ede266bfdb722a8abb0117e3737a26dddcd))
* **ai:** the sidebar pauses agents whenever one can be at work, and resumes them ([b5bb7a2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5bb7a2d3e0db4c693154e111c22eea4e7f6a2be))
* **ai:** the workspace pause shows on the strip, the card and Project Details ([839695d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/839695ddc5518bbbee3af015cc002fbee393b467))
* allow a separate SMTP login user (NODEMAILER_USER) ([d5b6240](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d5b6240204c1355ae11ea55a8f48fae5ddfd633d))
* allow a separate SMTP login user (NODEMAILER_USER) ([7bd9ae6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7bd9ae607c0ccc475aafed2b59fc7ffa593d4527))
* **analytics:** send the route pattern, never workspace or project ids ([5b44e6d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5b44e6d0cebdaf2ab5f38ea6a7d9f0269fc949f1))
* **api:** a query sent by the caller is limited to what the route reads ([66644f5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/66644f512c9991de182e2babf6fa9f7cd0ac4e6d))
* **app-connections:** accept the new place in nav preferences and expect six simple places ([03cd71a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/03cd71a965fe9a573e1cd9747372e9e29a6c6874))
* **app-connections:** keyed event ledger, full paging, rate-limit waits and hub rows ([2d30e7f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2d30e7fc53e076e4a1dea0928f426e1d8c1f58a9))
* **app:** find the people picker by its new title in the e2e specs ([a0a7c22](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a0a7c22c72bc005150cc68184684990caf2d07d2))
* **app:** what a newcomer met in the first run ([401e85a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/401e85afc8ccba2a97c03a9ba6fb10f508d52420))
* **app:** what a newcomer met in the first run ([60dde1d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/60dde1d09be73bd4819becfc7b7a5e5e1066eb99))
* **ask:** ask for the skill list only with the right to see it ([1f40087](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f400879172ef2e9863d638397eee44f3caec68a))
* **ask:** briefing fixes from the demo data check, picked name stays in the question ([ca2c819](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca2c819d65017077912d11ec145bc9dd2095f2ec))
* **audit:** the search box sends the keys its words label in the reader's language ([498e4ca](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/498e4ca522a32a3033a030ae718a6f60f5150153))
* **audit:** the search matches the words an event and an action are shown in ([a7b8a20](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a7b8a203e3882c12a7c5245875334115652da16b))
* **auth:** clickable workspace choice after a sign-in link; a way in for hosted owners ([9e0f3b5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9e0f3b562a4dc1d9f8b115860072fc1202daf929))
* **auth:** clickable workspace choice after a sign-in link; a way in for hosted owners ([e688855](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e68885520ef1c859fab4397dc674eaf536a02570))
* **auth:** keep the new invitee's session across the reload; keep the undo button's own rule ([733ff0d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/733ff0d9b85f9e03de000671123b1be765c8e535))
* **auth:** keep the tracker sign-in through the login page ([ada534f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ada534fc3d1287234d949d4c67b4f05bad9be0e4))
* **auth:** keep the tracker sign-in through the login page ([ec6e32e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ec6e32ebf94292ac3add1b7f47bb3a8bdcfcc99d))
* **auth:** leave the sign-in page before reloading after a sign-in link ([92f62dd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/92f62dd4654a7c8480547f5d82622eb0a5997bf8))
* **auth:** leave the sign-in page before reloading after a sign-in link ([32f1887](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/32f18877befbeea708574c95049de70006843ae0))
* **auth:** leave the sign-in page first only after a sign-in link ([256471d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/256471d1e4c3af98d2ea37f6c12aece3a30b2314))
* **auth:** leave the sign-in page first only after a sign-in link ([2747b31](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2747b316e9db2ae416e153452e5da248aee8ea0c))
* **auth:** let the single-card auth shell fill the page width ([c3e1e56](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c3e1e56d12bfe15a154a11d9a6c1bf81ca909a02))
* **auth:** reload off the sign-in page even when the router refuses ([0c4e47c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0c4e47c115bb6cde0233e6ce23a929a2cbab2d12))
* **auth:** remove duplicate help link and source-code link from login ([486e0e4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/486e0e4e9ff6c44a172371adc2a2a55e32627d2f))
* **auth:** remove duplicate help link and source-code link from login ([b2f3aa9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b2f3aa9d07aa757a50e008839f00ff30bae680e9))
* **auth:** set up a new invitee's notifications on the session that carries the workspace ([94a828c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/94a828ca5b5ce08412cb1582f35085d4dcf2687d))
* **auth:** stop appending stray characters to member invitation links ([b89bdca](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b89bdca775c2eddc293ffefe1ab6d307a5e2af22))
* **auth:** the control plane sets WORKSPACE_HINT_DOMAIN when it creates an instance ([c402d85](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c402d85df6b44f73cd7cb195b49b419fa9ebb428))
* **auth:** the invitation form puts focus in the name box as it is drawn, not on a timer ([881490f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/881490fff33c5a5b506de33db4c41500a5f9b128))
* **auth:** the log-in page says how to get an account on an invitation-only server ([f931e1c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f931e1c315c764f79e1c21d8b97a85f98d6aef50))
* **auth:** the log-in page says how to get an account on an invitation-only server ([33f0618](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33f06187bf412bf31ae383fc7603450f77e0ba50))
* **auth:** use a token for the setup chip hover border ([68499a7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/68499a739a482703c371ae5bd14e0ffec5ea35ac))
* **automations:** book a delayed job on the inline queue instead of awaiting it ([9e43a33](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9e43a33823dc249c0e07b868d7545ab161f82074))
* **automations:** book a delayed job on the inline queue instead of awaiting it ([0752af1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0752af11347664cae4fc21a0fbae27b4a2526b90))
* **automations:** the sentence box is left alone while the person is in it ([97133a7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97133a785dadfe7c6c02bba5c6e70678ddf28622))
* bugs the new unit tests found ([42aa8d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/42aa8d6c2aedeaa523b251c699c820c56b50495b))
* **calendar:** stack overlapping sprints in their own lanes in the strip ([16b8ba4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/16b8ba4519b79bc0b6627aafac3099c9b3e7bd22))
* **chat:** a conversation is found only by the people in it ([65ef877](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/65ef877271e55a68f3a7013a7916eef17b14cd2f))
* **chat:** the mention list is empty, not an error, when the agents cannot be read ([4ccce59](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4ccce5928ff54e7591fae4a91efec3d87fe88299))
* **ci:** trigger Docker build after release-please auto-publishes a release ([bd10143](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bd10143076422fa924435ad90d6edb5b0cc65bc0))
* **ci:** trigger Docker build after release-please auto-publishes a release ([6a06ad9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a06ad9e94064216970befa4b486fab650732aec))
* **ci:** unset empty CSC_LINK/CSC_KEY_PASSWORD before packaging the tracker ([6aec001](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6aec00155b0aa5a937822f664d7da39f6de7b9d5))
* **comments:** a comment an agent writes raises the task's unread counts ([1cc3e7a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1cc3e7a592a37009170b63858ca4435c393b26b2))
* **comments:** a comment from your connected AI counts as unread on the task ([dcd12a7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dcd12a70a47bbe1b6c89ac2f75ba3ad788eceed4))
* **comments:** a comment your connected AI writes shows at once in the open task ([748b1ee](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/748b1eef7c84cd95a6a8a1227ed9123179e0f18e))
* **comments:** announce a comment an agent or automation writes to the open task ([f051d5b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f051d5bb26de92224aab801d398f18defc733035))
* **comments:** opening a task's comments reads them, keeping the new line in place ([f382e6b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f382e6b13724b70af81ca84e73298f6547a7d818))
* **comments:** place a live comment by its id, never by its author ([83eb195](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/83eb195ed1f996ae1a5122a05f7a3be28ebaabc2))
* **connectors:** allow several accounts per provider and require companyId ([c131771](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c13177158b39baebda9e39eb1134a0435f3d7e34))
* **connectors:** answer the review of the new connectors ([6bec6ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6bec6ace00698c6fb013bd226eb112ffb38191ce))
* **connectors:** ask for connectors only where the server switched one on ([256882d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/256882db2b81d4abec72582eb82c74270be97bc0))
* **connectors:** build the 064 connector indexes in every workspace ([78a3542](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/78a354294e03b3498f9c079381c8823fffac642c))
* **connectors:** close approval gaps found testing the write cards ([010a9ed](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/010a9edef47a18d9951a8f080bcdc5fd6f349395))
* **connectors:** count every connector read and keep read tools to GET ([327306f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/327306fcc9699071da6d85f63f3169e4a68904ed))
* **connectors:** gate connection screens by catalogue flag and address review ([3283164](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/328316419cefd2ca9e388ae67dfcb76542c01a2d))
* **connectors:** gate migration 080 on the cutover to the google provider ([6201ae8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6201ae8656b39e23a113162b3390f481bb88c60e))
* **connectors:** harden company app set against partial writes and races ([82bc902](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/82bc902f8bc34dec2dee99c17e1adffec60d5454))
* **connectors:** keep Google reads to text and tell clients they reach outside ([94ca32e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/94ca32e828c06907c5ccf9538d926163e4d5ad3a))
* **connectors:** label the company app audit events ([419b1d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/419b1d932534fc4298bb71d459bd238f96867813))
* **connectors:** move company app routes under /apps and remove-safely ([5002a1f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5002a1f4651fbb9ec1e486ca67cdcb54875c4202))
* **connectors:** name custom apps and tidy the workspace connections ([d4092f0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d4092f0bd031c4d2322d7b82a99f20a18945ee4a))
* **connectors:** pass CI for the new connector routes, keys and pages ([4954805](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4954805b62e39974a1d577ac527f6a2fa6bba36c))
* **connectors:** point people to Connectors, not the old My connections page ([9136432](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/913643242dda8b8c888cb11b76b7f9dd31f070c8))
* **connectors:** register only the MCP tools that were reviewed ([e01086f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e01086f77a45f1b07585669c9fea2d89d959294a))
* **connectors:** remove Zoom and leave a late sign-in answer to the window ([eb8b722](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/eb8b7225ca92c417cd9fbdc7216b7d61c5053280))
* **connectors:** renumber cloud-storage migration to 082 ([a2f673f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a2f673f251f3625bfbfc3d268288be37637036cb))
* **connectors:** renumber the connector tasks and require a secret for a new client id ([27ccc0a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/27ccc0a201785a1e06c0fff9f9d80a380b325772))
* **connectors:** resolve generic google callback clash and defer product changes ([e8f364a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e8f364a0c857b7fc929c2b0aff027274be31c7e2))
* **connectors:** retire abandoned sign-in addresses and finish the Your connectors page ([c1e64f5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c1e64f5da8672ffae1d0c7b03274f47046df7ddf))
* **connectors:** retry failed revokes and end tokens left by races or switched-off providers ([d4d0f87](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d4d0f879ebd4d7ac12dd03b8423fd388585edaf3))
* **connectors:** retry failed revokes and end tokens left by races or switched-off providers ([630853f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/630853f5a45bd3d5afb8144cf5be2ec9fb42f18d))
* **connectors:** revoke the Slack bot token at Slack, and close the 074 gaps ([975c299](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/975c299f30ea210868f93e18c9f05caa58a5ee3b))
* **connectors:** save connection health and keep quota counts true ([6c5ae20](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6c5ae20c1527766053879976f170d6a177827431))
* **connectors:** save connection health and keep quota counts true ([b60f2d8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b60f2d8612b6fce9aafd446e64e335991b74f2ee))
* **connectors:** send no PKCE verifier to Slack, and test the Slack lifecycle ([e4e5fa5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e4e5fa56b54385464ddee5bcde7021519c8d806a))
* **connectors:** show on the card when a Google update clears a field ([887908c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/887908c3d2cc55e72b8c0130eccac76dca079059))
* **connectors:** skip the connect policy call when connectors are off ([a20c141](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a20c1411b3b992086bcbb3a0d6a8c645be43935f))
* **connectors:** speak plainly on refused writes and tidy the quota screen ([fea0695](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fea0695bb4c28043220978482b0dbe1e8352016c))
* **connectors:** sweep ends a member only on a definite no-seat answer ([93ec91b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/93ec91bf14d3413389d0f9d097cfa3414a6097e4))
* **connectors:** translate Google card wording and test what 071 left out ([33a042f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33a042f93af4e457c277ba11f499b7f7fb20297b))
* **custom-fields:** a computed field is worked out again outside the request that changed the task ([df65768](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/df65768b1dc94113a51235dda2bd9161f7463da7))
* **custom-fields:** a field's use is counted where its asker can open, and a delete is recorded ([de4bb8b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/de4bb8b231411413698a10f9d79a9a0cf7be1cef))
* **custom-fields:** a formula and a rollup are worked out again at each task write ([210473e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/210473eebebfae10a62e94845ba0dc2e0e5dc181))
* **custom-fields:** a formula made after its values is worked out at once ([f7ca60c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f7ca60cc90e41e7182f2e46c0781fae3476d370f))
* **custom-fields:** a new or changed rollup shows its total without a second save ([a3218bf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a3218bf635c25e758fff4c04c6d1308e189ef74d))
* **custom-fields:** an AI field filled again after an agent's edit says whose edit it follows ([3746ce7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3746ce7b4ead6cd4d13e223383cd0202d4358e9f))
* **custom-fields:** an AI field filled again keeps the limits of the token whose edit it follows ([fd7c715](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fd7c7158352e6007bedd110bdb6f9862a3a1cd2f))
* **dashboards:** a dashboard's cards are saved by a signed-in person ([c93c963](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c93c963c73165cb65b704199914be6b8716aac80))
* **db:** put the database name before the options in MONGODB_URL ([4f09e5f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4f09e5fc29ed33ff17b2bbebb2ce2d7eeefd97b9))
* defects from the 046 leftover hand check on staging ([af2d746](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/af2d7466808d1eda59527ef1b9f39ca5d31556ee))
* defects from the 046 leftover hand check on staging ([b278601](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b2786019aa4f0934cb73e16ddd840d2d320511ad))
* **deps:** bump mongoose to 8.24.9 for CVE-2026-125120 ([6d4daf9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6d4daf9a0f5f5e64f70154c1c5c7bdbb6933d0b4))
* **deps:** bump mongoose to 8.24.9 for CVE-2026-125120 ([97608c4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97608c4f2de1bd260fcaec094469ae2ec28148bc))
* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([8476b84](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8476b843166ba3a7bed5f58aea89e229a361313c))
* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([e6bb3ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e6bb3ac8b5a0e4569962b2f10a5659179064c4c0))
* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([2e45973](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2e459733893d11dd3c2f2efd2d9b08feca37688e))
* **deps:** clear the critical CVEs the image scan reports ([179efa0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/179efa0d92e107ec669b746b58eb58cdcd5369cc))
* **deps:** clear the critical CVEs the image scan reports ([9f5d720](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9f5d720414d529f5cbf74009be4a6dcfc19d8884))
* **deps:** clear the critical npm advisories on staging ([924c12a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/924c12a44d50643e92bc7890fd684db0b53cd97b))
* **deps:** clear the web app's critical protobufjs and websocket-driver advisories ([abcdb56](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/abcdb56155aaf0d9f5731f21c17ee2cc022d7835))
* **deps:** install @modelcontextprotocol/sdk in the production image ([51996b3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/51996b30f594d2a7375961dd551276b1dc230e22))
* **deps:** install @modelcontextprotocol/sdk in the production image ([8f4ac5f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8f4ac5f98fa47bb34fff1a61ff579e5e8a60eb77))
* **deps:** install @modelcontextprotocol/sdk in the production image ([19820e2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/19820e2fcae86dd0c896929626fc09f998a78e61))
* **deps:** sync frontend lockfile with pdf-lib dependencies ([2784951](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/278495125a48a1885bfb0663a4819616f5bc1fb4))
* **dispatcher:** agents are refused before the off switch, and its task routes are mapped ([b4a3ac9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b4a3ac9e3317fec53372f1983743f6a1136b70f5))
* **dispatcher:** an accepted suggestion names the lead who accepted it ([635a0fe](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/635a0fe90e8d3d6239a9ab23c5a3dd89301b276c))
* **dispatcher:** the card framed like assignment rules, blueprints named through i18n ([726967f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/726967f8d3e93392f06735ba2f5954589792d9b5))
* **dispatcher:** the model guess reads a workspace's edited role text ([e0b8e8f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e0b8e8f31500bd10018e10465f3a82f1ebf4e3a9))
* **docs:** a switch row that says what it does, a styled people list, a placeholder for a new title ([65928db](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/65928dbfb1557769797b76c40cc3eac0c8322b1c))
* **docs:** a title typed before the editor has drawn is saved; settings text keeps its contrast ([aedb038](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aedb0389ac16a3b7994fcc5262b541c794117e63))
* **docs:** drop the control-character regex the backend lint rejects (task 088) ([ef667a4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ef667a4bc8f3761e616789bc0ede8e3eea9dac87))
* **empty-state:** keep the padded empty state inside its card ([6ef5286](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6ef528640de05b340452c61f2e545427b0395094))
* **entitlements:** list the workspace limit guard in front of the company create upload ([92e0486](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/92e04868a3b7485582a7667ceac5a2d635acebcb))
* env update ([155e160](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/155e16055a37eb22b3e1df9a54aa88807432cbd5))
* **events:** a conversation kept among the tasks is no task event for a webhook or a rule ([400cdab](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/400cdab87e6b24b899323401f0d507a760385050))
* **fields:** a rollup offers only the subtasks it counts ([b8be7ad](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b8be7adf4d5207f41defbddbd5da00e98579f014))
* **frontend:** object and array props default to a value, not undefined ([e346161](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e3461612019e9c400f5a984720de9dbd50d3d52e))
* **frontend:** object and array props default to a value, not undefined ([0479256](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/04792561826e1cc3fbd5f6bac235b847f2075b7e))
* **frontend:** read optional fields of object props that now default to {} ([dff0292](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dff02929e456baead1b412063b183f09a9bdc5a4))
* guard assignee removal, close one-person picker, store date-only days ([7d10f26](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7d10f2625ff04613c125a267a3189a25b923265b))
* **home:** keep the team's proposals out of the waiting step ([fc6cf2e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fc6cf2eea9f34a0fcb654598397d451aedbc5fea))
* **home:** the waiting card's bottom link opens the Inbox tab that holds the proposals ([f102464](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f1024647f4085f38c666131a3e022dae67f7ee41))
* **home:** what next points at the person's own work before the sample project ([c5a8242](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c5a82425590d93091186193b810587d9aec672a6))
* **i18n:** a list is called a list, a folder a folder, and one project a project ([f0749c7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f0749c7190ed8abe4b3983184ca49ac2312fab90))
* **i18n:** keep html lang and dir in step with the active language ([1914458](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/191445851c035f6e220c9034a06212fd0598d52c))
* **i18n:** label the clinic blueprint and its teams ([cdef142](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cdef142fc34b96913b61dbfe7b6189f3282fcfe0))
* **i18n:** spell the ecommerce blueprint as E-commerce ([ef1cf7b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ef1cf7bf04ec735fc957c1d06ded6e471006d391))
* **i18n:** the two new agent actions have plain labels; the wording spec drops a removed string ([11660fa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/11660fa9e291f0e8c0ea31bb5d4c5a702cda4e0d))
* **i18n:** word the issuer error without the setting name ([8e4f6e3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8e4f6e375583625d39a03563aa9827f0db98126e))
* **import:** an update from the file moves a status the way a person does ([e386d45](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e386d4532ca0dc3a9e0802c6581514a1bffdfd69))
* **import:** the confirm button says update when the file updates tasks that are here ([d4a7395](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d4a7395253ba8503cfd0b6df2a644d16fefae446))
* **import:** the import dialog loads a project's lists when it is picked ([f0580df](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f0580df602ebfcffac7c422e5a884f4c5d94e930))
* **inbox:** an edited approval sends each change without its preview ([2ae2d4b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2ae2d4b89da3226627ce38e78660007c4ec87762))
* **inbox:** give workspace notices the uniqueId the notifications schema requires ([6a7da91](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a7da91a4d66e120c46909aae6c62e5c68bfd316))
* **inbox:** the narrower rule for a review item follows the base rule ([4c9eeef](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4c9eeef52aecc8c6ff838f89902a8a9ac03d9193))
* **instance:** give the restart audit row words and list its route ([155ca74](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/155ca74282517375f36a882975a89329b45073d0))
* **integrations:** allow only api.github.com from the card and clear refusals the list now admits ([e7eea52](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e7eea523db42b8a54f010cd05df111e10d3c8dda))
* **integrations:** finish GitHub sign-in on the signed-in page ([5c15682](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c15682fe6926d2f2ce627dd499493e12c3923dd))
* **integrations:** github says when the server may not reach it, and an owner can allow it ([944c7de](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/944c7de0e586a28baeccb87b0f4cb6402f72b611))
* **integrations:** github says when the server may not reach it, and an owner can allow it ([8402bab](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8402babe45f2bfe6fffb656bad9db8e7c325a840))
* **integrations:** one shape per GitHub row, pair-level mapping writes, per-viewer errors ([49ea1ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49ea1ac2a0c9eba5cddd656e60c5c940157080a6))
* **integrations:** open the section the address names on an open page (task 106) ([7c47809](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7c478093050193bd608e7441a87cc087b1602f92))
* **integrations:** revoke with the issuing GitHub app and don't hold disconnect ([3d40da5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3d40da5870656c808894ca500545cfc159694b5e))
* **integrations:** the GitHub card is one Connect button that goes to GitHub ([376478d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/376478dfb8b418a2e874a45ab36e8cde86db58a1))
* **integrations:** the GitHub card is one Connect button that goes to GitHub ([63d2bab](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/63d2babbf2e42e23212e148165e6abb57cfede5b))
* **invite:** a signed-in person with no workspace can open and accept an invitation ([a2919d2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a2919d2e5dba6e8ca837c2f508c30f113c03f629))
* **invite:** the mailed link renews a signed-in session before the workspace opens ([1f9dbd3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f9dbd3b152db15c42707b9619cef4199978a0ca))
* **invite:** the session is renewed before the joined workspace is selected ([9f881d2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9f881d24a8310ba3220f4c5077e20cd942158bb6))
* keep admin grants with the owner and pass ci lint and specs ([2181c55](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2181c556e08b7f68fc465c77bb23d2c6037cb48a))
* keep ids out of Google Analytics and keep a workspace's path for the tracker ([3033259](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/30332599de97c866295a81d209d9045481a60aec))
* keep the muted My Work placeholder readable under its opacity cue ([1fd8f34](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1fd8f3482feff0f19ff7f5e64269ca3c79ef9b29))
* link the remaining help.alianhub.com references to docs.alianhub.com ([87ae741](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/87ae74142a8d9c2023669befc7f6c748d4ec4a15))
* link the remaining help.alianhub.com references to docs.alianhub.com ([0459018](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/04590186b34bb879057b2d65d03b4ea586e130ef))
* **list:** a group a task moves into updates its count ([a1ab24a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a1ab24a4c308c0bd09b85583a03c11af73a87ba8))
* **list:** a list's own counter follows tasks moved, created, trashed or archived in another tab ([533a161](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/533a161b7b363cc50b11fa873f94579f6478b594))
* **list:** configure status shape per task type ([bb64551](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bb64551f05bb4d692b984e4cef9326f07d0fd945))
* **list:** draw the diamond as a status shape ([a6943be](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a6943be364c2e3ecd67cfa2a643acb1bb0759040))
* **list:** keep the tags column visible when project data refreshes ([600b7c0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/600b7c0370183114f0e9adb9b4a90f1fce855f47))
* **list:** keep the tags column visible when project data refreshes ([#1854](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1854)) ([cd00b7c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cd00b7c1eaf4cbd5668854ecf05f519f1960e4ed))
* **lists:** announce task-count changes and drop the empty starter list from an AI-planned project ([35d831f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/35d831f44883cb24cc68758458a15180c054d306))
* **lists:** search sends text and says when it failed, Show Archive lists archived lists ([6913816](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/691381627a63d33adc5b616d84d7b32ecc19063b))
* **list:** unread comments show as a chat count on each task row ([1fc70ee](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1fc70ee2e31cfa8df7d056e61a78bcbd348aadde))
* **list:** unread comments show as a chat count on each task row ([5710b8e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5710b8ed757c0f3442054f128ce093cb3893c666))
* **managed:** back up a stopped stack by starting its mongo alone ([8389bc1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8389bc156f4670ac0e9e3995cad1b9d0943a4c22))
* **marketplace:** allow uninstall of bundled plugins with soft-delete ([16917d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/16917d9d25ec1138d74f5355778ec7a5c8a3b4d0))
* **marketplace:** correct SVG import paths for case-sensitive builds ([817f372](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/817f372353287894e64e863fd4bb0d20c2f77521))
* **marketplace:** use correct maskOf import from iconMask utility ([1b9ff08](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1b9ff08cf3540f02b5bc3c7f8e777f9cf52a02f1))
* **mcp:** a batch is checked against the connection's actions before its changes run ([199724f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/199724f89ed60a1836e348c7444655b38aa63337))
* **mcp:** a conversation is never read as a task ([854710a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/854710a4f2dcfcb1de621dcbf00eabf2fbed592c))
* **mcp:** a conversation is never read as a task ([b8b4b64](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b8b4b64b20e06f721cfdf81efb05f1af6fd125de))
* **mcp:** a mention in an agent's task comment reaches the person ([25fa1e4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/25fa1e4f0c1bbca5d3721a5d9475575e57b2d094))
* **mcp:** a mention in an agent's task comment reaches the person ([e9ef5ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e9ef5baa79cc6300af5dd2a43c28cd0e70e40932))
* **mcp:** a time entry with no start never defaults into the future ([2e8ad3e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2e8ad3ed520a06d2fe0571f08f9379ea801cd209))
* **mcp:** a time entry with no start never defaults into the future ([56f5edb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/56f5edbf39038be68bf9ef99ca40a1632b9e2ef7))
* **mcp:** a workspace-wide write is checked against the token's projects first ([4b203f0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4b203f09b494eece1220449ef5f75fc2ee7d24ac))
* **mcp:** an unexpected tool failure gives the client a general answer ([c74f765](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c74f765345b80684a72a6297a59e11dc5f09f87a))
* **mcp:** approving a new doc asks again for its parent doc and the workspace ([511fb1c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/511fb1c7b69209e654aff74625cc2ab3450f6962))
* **mcp:** dates read as the person's days, and a tool lists saved views ([8c44e0f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8c44e0f0958b4a49f801de500c1f26105b50c3e8))
* **mcp:** every comment tool reports who its mentions reached ([4d70075](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4d70075f926984083e7315da717a1c4358800484))
* **mcp:** every comment tool reports who its mentions reached ([a5cb91d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a5cb91dabb0fbedcb476b1ed7fe0eb60589e8046))
* **mcp:** fewer needless holds and conflicts on a person's own AI's writes ([6e029ac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6e029ac6257271c9e607d9b78c58b2248985d220))
* **mcp:** fewer needless holds and conflicts on a person's own AI's writes ([a4cf0ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a4cf0ba0c2081470fcee44ddade6ba109c57964c))
* **mcp:** grant requested scopes in open consent; align tests with opt-in approval ([6340965](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6340965df798d85b07c5459d10792e16e3aad047))
* **mcp:** keep an agent's read current after its own bookkeeping write ([0f52819](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0f5281946e5b62b456036477e27cb9ddef8d2d02))
* **mcp:** leave the batch rule to the tool's description and reply ([61943ec](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/61943ec4db7d94c5263232ef77df3450ad6f814a))
* **mcp:** list, setup, automation and goal writes need the manage grant ([c751343](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c7513435d1260912233c459c0701209e24e57c50))
* **mcp:** members list shows the people of the projects the caller can open ([f25e6e3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f25e6e3dd783080389408582d386527d1fbe5cdf))
* **mcp:** narrow list reads, approved-change reads and link moves ([5eac904](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5eac90499a176d7d60625c15b9f8017a95176f08))
* **mcp:** read search filters from open projects only, and add or remove a tag once ([c2c694e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c2c694e6ddb9ff57547cdacabfc553b43ae4a556))
* **mcp:** reads answer the same for a thing that is not there ([ee8e138](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ee8e138f184cd701803aacabd1d466be5ce31a94))
* **mcp:** the pull request tool answers one way for a pull request on no readable task ([92bf80e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/92bf80e885bdbc770f68c67961276460f69ad2c4))
* **mcp:** the pull request tool follows the task list rules on every path ([84f35c9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/84f35c9bc48709381b703af1554cfa30449400f3))
* **mcp:** timesheet days end on the next local midnight, and time is not logged ahead ([e3b7679](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e3b7679c5614e8e8c4e0a7aa626e964c1bf33e22))
* **mcp:** timesheet read follows the web timesheet's list and project rules ([3999ca7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3999ca7cf4bb65a5dd77b3d45f114824be8d73c7))
* **mcp:** tool access follows the same rules as the web app in every case ([02a43a9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/02a43a9925d31ece4bfdf984e6f805fbab45b327))
* **mcp:** undo of a new project says why the project stays ([f135047](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f1350472685809aff85932b52d1eb57081e1f83c))
* **mcp:** what a connecting agent is told fits its length limit again ([483e0b2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/483e0b2c9f16cd2217a2256355bf63a686f1eeea))
* newcomer run 2 and hand-check findings ([fc13864](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fc13864905f773962bf56219865bc18ec57aee50))
* **oauth:** accept clients that name grant types the server does not run ([4e21a8a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4e21a8a387e7138f06588bad11e9220c972d5253))
* **oauth:** accept clients that name grant types the server does not run ([d0e9eee](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d0e9eee20561f7a17282f4f5dbe8fd104b27f59c))
* **offline:** an offline edit the server refuses later is put back with a message ([1b7c4fc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1b7c4fcdddd42a25738d98ffc5142e1b8cf840ef))
* **onboarding:** sign a new invitee in and keep the tour card off the first rows ([14f4863](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/14f4863b53237a30d1a1db98139e9db3f55bd11a))
* **packs:** a blueprint pack brings its starter rules and tags and turns routing on ([8dce7d4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8dce7d42c475afaaf74d37b5d27e2bfa7fe9fbd4))
* **packs:** a blueprint pack brings its starter rules and tags and turns routing on ([7c333f7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7c333f7e5b3d0ace9ce4f235a6598a298c2baec1))
* **packs:** add waiting tag rules without the pack lock and keep routing while a pack remains ([20d30c2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/20d30c21e227ee6d0596a516a42428bc0b37af2f))
* **packs:** merge dispatcher writes onto the latest revision so concurrent ones keep each other ([7960aaa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7960aaa29b293d93ecc02eabac89dbf8c3617f36))
* **packs:** skip fields a person declined and keep fields an applying approval makes ([b6416df](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b6416dfece1c7f025e350404725fa5d84167c4a4))
* **packs:** unchecked saves take their own revision and undo removes rules recorded late ([f2a018d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f2a018dc61a7138345a5c14f2650439fdac5ac53))
* **pages:** doc writes follow the rules of the routes beside them ([8f89ecc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8f89ecc227dadcb240f123b777c2271e32d03031))
* **permissions:** gate project-wise permission UI by plan feature ([044d623](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/044d62320832422052884dd972cddd8935cb4bfe))
* **permissions:** gate project-wise permission UI by plan feature ([bbd92ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bbd92baf155c17616570a9017c8302d58f40bddb))
* **plans:** the plan catalogue is read by a fixed query and changed by an instance admin ([e0f08af](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e0f08af76ad45a97cb3b736229558ed100d1cf80))
* **plans:** the plan catalogue is read by a fixed query and changed by an instance admin ([b5ed6b7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5ed6b7c64c2f5c406a7eac875530642e746c37f))
* **platform:** keep the lastSeenAt write off the request path ([979ef1b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/979ef1b50fe59a6b2190bede3bac9aff10a20fb5))
* **platform:** keep the support account to its support session ([5b80b5b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5b80b5b280b88822ecd8979842928e3c3f22e1e2))
* **platform:** key the lockout on the trusted request address ([da14cc1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/da14cc1b5976c95d0f4b2d9f80ab89f98cc44132))
* **plugins:** add pdfTools to nav IDs and MCP_TOOLS_PDF to settings catalog ([80d753b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/80d753b1131c942ae39415b958c08be3e44c730e))
* **plugins:** add sidebar/settingsPanel/widgets to Mongoose schema ([664d951](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/664d951b27f7c877ad7ab73154d5db8ddf0a7cb7))
* **plugins:** cancel in-flight pdfjs render before starting a new one ([6380edb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6380edb2b84662ea74069a583cab3559d9337c9f))
* **plugins:** exclude pdfjs-dist from Babel transpilation ([641da66](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/641da6657b01738384dbebf5d2e78d1749d724e0))
* **plugins:** harden registry, iframe security, and performance ([31eace9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/31eace92f5d830c2f61cac96ef9089b08bd3fd93))
* **plugins:** improve PDF tool UX — reorder, filenames, viewer preview ([403ff2f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/403ff2fea752cdc33d381b63abd1d319ce9d173f))
* **plugins:** prevent render race with generation counter in PagePreview ([9f9ea7e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9f9ea7e4e93630c258dd206129d38c2863f3104d))
* **plugins:** resolve all CI test failures for marketplace + PDF tools ([0d09790](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0d09790f8584c9b9e3b001bc6197876dae37d376))
* **plugins:** resolve merge conflicts with staging ([d6493c9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d6493c9037f700c58b0c19afdb371e39811ea308))
* **plugins:** rewrite all PDF tools with visual PDF editor UX ([d12a830](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d12a830727f852fe3b350d5cc872df7e11e24c81))
* **plugins:** secure routes, add admin guards and per-project toggle ([90fe57f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/90fe57f7cf7735d89a702daccfe316fd451005f4))
* **plugins:** simplify pdfTools icon for better sidebar visibility ([f969179](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f9691797a4ea65c7d3c66985ab2f391a28048296))
* point documentation links at docs.alianhub.com ([b9c6134](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b9c61343a71fac1969cd4e635187d644bb95a511))
* point documentation links at docs.alianhub.com ([a6824c9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a6824c9f2487c37865604e9e74204d11c5f10b7b))
* **project:** a pasted site address with no path holds no proposal id ([ca35d25](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca35d255915beebc254931235cf7222398e03c76))
* **project:** line project detail values up with their labels ([a4bd22b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a4bd22b4fca880c18bd2e5a60f07fafcf152f1e3))
* **projects:** a copy of a project without a currency takes the company default ([d361f02](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d361f02e68b77dfc67d7e7a7d79d167ee1df72df))
* **projects:** a view added elsewhere shows in the open project's tabs without a reload ([6a8f092](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a8f0920aeb879bbb2e88d00de0e56157c3389fb))
* **projects:** redesign the New list dialog ([2f45275](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2f4527561ecc02e16190343259896c71bf6747ef))
* **projects:** redesign the New list dialog ([a380164](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a380164a7e0981932641550fd0f04e56cbcd08f5))
* **projects:** split project details into Overview and Setup & AI ([ce6671e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ce6671e22b5adb2e393da3a85283c76a65e76a0d))
* **projects:** split project details into Overview and Setup & AI ([d7f5eb9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7f5eb92c00318a1a42f1cf8f1261e000a707ac8))
* **projects:** stop the toast loop when switching workspace from an open project ([c9317ab](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c9317aba9adafa93ca21fea360e828921a7286ff))
* **projects:** stop the toast loop when switching workspace from an open project ([5624844](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/562484411d7f74642e9bc762a899fb717a5cb35b))
* **projects:** the header buttons, task panel controls and menus share one style ([a55512e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a55512e7592e6770c2a6cc590728ee06094beb55))
* **projects:** the header buttons, task panel controls and menus share one style ([354635c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/354635cfa90625926ccab4f210dc07f7ccf639ff))
* **projects:** the new-project pickers open above the modal ([a45023a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a45023a66399c8cc8e070aa5f681ad1070ce93f0))
* **projects:** the new-project pickers open above the modal ([a2184f3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a2184f38c09b7415d83d4ad29a2a1e76d58c8395))
* **projects:** the page of a folder deleted elsewhere says it is gone and offers the project ([ef5a8d5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ef5a8d5f7946ea8a6e03f553e3c9f8449abbaac0))
* **projects:** the projects page always offers a new project ([fcb367d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fcb367d6f6db21d20704f75991ee2b3d14a8c485))
* **projects:** the projects page always offers a new project ([8dd76b3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8dd76b3034856f31fede67aea41be08a2f631dde))
* **projects:** the sidebar reads its project list once after a hidden tab reconnects ([e69f8da](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e69f8da9d934989956ef5e3e77739f8e76edc128))
* **realtime:** a room is joined only by people who can open what it shows ([ed635d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ed635d62f67bcce509faf0d1950846dc214da88f))
* remember a company from the address only when the person holds it ([b687885](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b68788500453e29f0848621cd4d5a06f58cd91f9))
* review of [#1681](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1681) — sign out on a failed join, scope the tile scrim, reset the Open link ([4c1e49a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4c1e49a742d0323f8148d12dd8b2e5ec9eaca4eb))
* **sample:** removal tells open clients, empties sample lists, takes only the seeded goal ([e37c690](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e37c690293f695f33e57ac362a161302b2bdbf46))
* **scripts:** run the screenshot script only against a MongoDB on this machine ([#1661](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1661)) ([1121e6e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1121e6e466d4094c8833d2e5fa4529ee8cb84bb1))
* **search:** text typed into a search box is matched as text ([ee391e1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ee391e12b0605b6fc9ba3781ec3a0e954086e2ae))
* **search:** the desktop tracker sends its search text as typed ([5bdcd98](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5bdcd9801922019078fe24d2d1d72475a439e383))
* **search:** typed text is escaped by the server alone, in the time log's named stages too ([d5ae50a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d5ae50ab431fb6c669e629c06691e022f5348303))
* serve the shell as middleware and unpin the ai-connection test clock ([3309d15](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3309d1594383b4b473ff6c388e943939dd1bf0b1))
* **server:** a rule woken by a token held to some projects keeps that token's limits ([571e273](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/571e273e852917cf29ad56161ea6eba892f7a2c0))
* **server:** an upload keeps the context of the request that sent it ([107be94](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/107be94eb6921c0fa7bd032c327ac5ac69de4e4b))
* **server:** the limits of a held token travel with its MCP writes, and the chain is counted further ([18df8da](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/18df8da03520fcd23d18d896e8e62c19f60a6406))
* **server:** what hears of a change is told outside the request that made it ([9f5cbb0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9f5cbb02a4753152de110761d509346d541992fe))
* **server:** work that waits after a write runs outside the request that started the wait ([f60ab79](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f60ab792097ad7e1698e3e387e556b42f23e6a0d))
* **settings:** default new users to System theme and Full menu ([cecfcfc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cecfcfceeafa4accb5abe245cb44ad28798086f9))
* **settings:** default new users to System theme and Full menu ([d9e70d4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d9e70d46c7313ee487460765ac2977595b3c635f))
* **setup:** a plan is stored, checked and shown the same way on every road ([6efe0b8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6efe0b85795b016578ed6bd7d4e92149511a49a6))
* **setup:** the plan card after a first look in the browser ([bce07ff](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bce07ff06602de40ae7f54d614a2f9cf8db1eb7b))
* **shell:** centre rail labels that wrap onto two lines ([c8cf1f7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c8cf1f7f4e12f46c452db9c619dca61d3dd4a8d4))
* **shell:** fit the app shell under the demo banner ([079e770](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/079e7706d21b68fd3ea6bfeadc2a46f708f64afc))
* **shell:** fit the app shell under the demo banner ([1c59c66](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1c59c66a7efc424105bc10823888c962d9cc070e))
* **shell:** let Projects and other pages scroll after Home is opened ([3da29a9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3da29a9e3d1c84bc79923c23f9801120180b9cfa))
* **shell:** let Projects and other pages scroll after Home is opened ([9ab31a5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9ab31a53f4ae39462b8a713e0237c84e3466a52b))
* **shell:** the c key and a sentence typed early are not lost to a late answer ([fa838ad](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fa838ad45bdcded76180d2fd5172d1cb8d4b2361))
* **signup:** a failed save is not answered as done when joining, inviting or setting up ([6ada88e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6ada88e33497693268d021901d888e9282930b57))
* **signup:** an unfinished workspace is taken back, and its reason is translated ([fb154d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fb154d65aee4aa06498797c76f658bb1aa84a0fb))
* **signup:** renew the session before the new workspace opens ([f474ff5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f474ff56aa4aaff3dd26b014be92e578a6594c7b))
* **signup:** the last step makes the workspace and says why when it cannot ([ed7145a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ed7145a6315940f5ffd17e498542cde27bf4f962))
* **signup:** the last step makes the workspace when no ready-made company waits ([7660f3e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7660f3e1b6db60dc796bfb217bc0f08a8030762b))
* **signup:** the workspace's own row is stored though sign-up asks for no country ([b445de8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b445de89706e99cf9b4e66664af76a08af10f3d8))
* **signup:** unfinished workspaces are taken back; joining opens on a fresh session ([7e89a35](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7e89a3548613193315da3e2b26856de3a35d1a40))
* **signup:** workspaces opened without a company row get the row sign-up writes now ([517734d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/517734d0a6037c683f1b4e26c990403b2696e22a))
* **socket:** live events name the company they were written in ([084a921](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/084a921931a01e238e7b98973b5b8d6b88db72a8))
* **sprints:** a list rename reads its company from the request header ([6a0e280](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6a0e2805f1076e185fe2dc3abb152914a70c72bb))
* **sso:** keep the return path and finish every SSO landing ([3874747](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3874747d9da0e60cec2bf270be884e816673b253))
* **sso:** land OIDC and SAML sign-ins in the workspace ([64b315e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/64b315ec2d14c5d73c365841eaa85f2e36b8582b))
* **sso:** land SSO sign-ins in the workspace and keep the return path ([156ae4c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/156ae4c1f54de49bd89f20d124a49b65356d9142))
* **sso:** stop a remembered account booting under the SSO landing ([09c4c0e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/09c4c0efd8cf66c25021778f4a0158369daa6c78))
* **sso:** stop a remembered account booting under the SSO landing ([d51dac8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d51dac8d7fc29af1c78fc98a1b981a8534e09371))
* **storage:** keep the uploader's id first in a Wasabi profile image name ([c91c4d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c91c4d6c3d6384d5bbf8596642e2395bff986d81))
* **storage:** keep the uploader's id first in a Wasabi profile image name ([a493e94](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a493e94a6bd2b4a188fc812ed26964b74f3a6f3a))
* **storage:** remove the stale bucketSize field blocking uploads ([765e55f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/765e55fe3fb61b5731c52af311d984c322dcd03b))
* **storage:** remove the stale bucketSize field blocking uploads ([cacb790](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cacb790d26029d11d135c74633a3dd8f378a49e0))
* **tags:** list view shows new tags and the tag picker reads in dark mode ([5f9b97d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5f9b97d22daf06f67f3adfe64b36618f026ee6e5))
* **tags:** list view shows new tags and the tag picker reads in dark mode ([73aa686](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/73aa686f444463bef8261d7cc0d42a9de4348df3))
* **task-detail:** apply the properties column row style again ([423f91e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/423f91ec199d0b910835629eef0ac76d425ea171))
* **tasks:** a blur saves the task title like Enter, and an empty title is never saved ([8637d7f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8637d7f404cafff3aad57b30224a3613e7092cc0))
* **tasks:** a conversion inside one project keeps every status as it is ([493e6a2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/493e6a245651e09436fb6ce2a9c29f88186a80c4))
* **tasks:** a move or a convert from the list menus is not announced twice ([013e991](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/013e991d20000adcc6e344b89182679145ed4c64))
* **tasks:** a move or a convert is not called a delete, and toasts are spelt right ([cb7f536](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cb7f5366c6753ac9a0b3dc52b318b321ab3c5faf))
* **tasks:** a repeat, a mail and the project generator name only people who can open the project ([73c041c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/73c041ca6652786e0edf10610cfdafb1d529d885))
* **tasks:** a task write reads what it names from the stored rows, and always answers ([a81f35a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a81f35ae707c85315bb43b4675e8efe1c356ad99))
* **tasks:** a write names a project the person can open, in every permission mode ([bffb06a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bffb06acf7f08f41b60ac62fc5cad2a4d6ab6b30))
* **tasks:** bulk status and tag changes store what each task's project defines ([cd824b6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cd824b6bbcc4e2424596aee684eaed540ea63a0a))
* **tasks:** keep the estimate reason dialog's text box inside the dialog ([28e8113](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/28e81130b2bd9fb8f997004a878ead72b69d9eb3))
* **tasks:** keep the estimate reason dialog's text box inside the dialog ([86ea8da](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/86ea8dac170708a372c71d3f50cba0c042f5af5e))
* **tasks:** property rows in the task panel keep their height ([b5f6e40](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5f6e40dc47099121f6dc5ff6829f390f0d585e8))
* **tasks:** removing a task from a list offers Undo, which adds it back ([3c29fd8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3c29fd8523bc1333780fe22a934aa7d7caff0939))
* **tasks:** size the flag banner and dialog text from tokens ([656e25b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/656e25b7372ab9216b3b047f648ea690ce4f97e6))
* **tasks:** the add subtask row takes the cursor when the list's add row is open ([2be3b8a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2be3b8a64f51ed8e30d57d584603c5d5f48a8b92))
* **tasks:** the list cascade of a removed project is its own helper, not a task action ([3a73716](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3a737164acfa8c9d8218bc4787c973752aa1aecc))
* **tasks:** the task panel reads the depth limit the server and the List read ([49b3a34](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49b3a34e2d6e80a6c2de95fb1f5b900158d1a2f7))
* **team:** keep activity times on one line in 12-hour locales ([e77ca5d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e77ca5d8c1213c449e945cde10a27e710deec7cf))
* **tests:** accept any major version in the version smoke checks ([314a1f6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/314a1f603329f70881c6230edb2cb37660226672))
* **tests:** accept any major version in the version smoke checks ([2767c19](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2767c191764e9cd7ecbdeb1064e09d6d1512fdf3))
* **tests:** mock updateChecker in upgrade tests and register new routes ([208e1e6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/208e1e6a880cf739fc0e7e9394d0f2f9e65250c0))
* the limits card, the paused chip and the other defects of the eighth hand check ([18ff99c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/18ff99c8d281d6dcfdfd96421d48c90fa53bd0b4))
* the seventeenth batch, merged as one: settings and decisions are a signed-in person's ([e906e6a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e906e6a8d8bad083ae94d07f233fe1d9d0990e45))
* the twentieth batch, merged as one: approvals, limits, web routes, queries; lists live ([09cba00](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/09cba00236783e92dfd2ca2ded4877cea188359d))
* the twenty-second batch, merged as one: task writes, small access holes, colours, plainer words ([af1e424](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/af1e4246013574c0a16c570df65d6ba3d38715ee))
* the twenty-third batch, merged as one: agent rules on every road, conversations, sweep fixes ([a24135f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a24135f19658aed1db61b432203557f0c68a03c1))
* **time:** a refused or failed timer stop keeps the timer and says why ([2ef6049](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2ef60491ff03dd96f0039da3e53fc90653af93e4))
* **time:** refuse a timer start in an approved week; one total on the approvals card ([0b60766](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0b60766b35f7dcb62f973a13a6859a392bc0af97))
* **timesheet:** pick a custom report range on the app's calendar instead of native date boxes ([dc4a60f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dc4a60fcdf47d2d0b0af826daec34ddb1d60e41b))
* **timesheet:** show each tracker screenshot's box and loading state from the first paint ([ba40d98](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ba40d98d0ab910dcdc4ac5d819893159e0b153de))
* **timesheet:** show each tracker screenshot's box and loading state from the first paint ([af9dd1a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/af9dd1a729f534729ace27d3568dd90dcf5e2159))
* **timesheet:** the tracker day is read in one call; the priority filter shows the app's icon ([72caacf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/72caacf848679eed422d2f5d5d4005f2dce424ff))
* **tracker:** name a workspace served under a path with that path ([26716b3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/26716b3ea5c088ec4d18ab583c61f18f93582143))
* **tracker:** return to sign-in when the session cannot be refreshed ([30a5d0e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/30a5d0e298633cef5a4f2f9b6e55014ec0ec4d90))
* **tracker:** return to sign-in when the session cannot be refreshed (ABFT-73) ([1f4e526](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f4e52611eb5cd4204aaa5188cfef0550e227f93))
* **tracker:** show the sign-in screen when a workspace refuses the code ([5a474f7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5a474f74a774b64301703aef4444898cc9ef324d))
* **tracker:** start the main process and deliver every connect link ([cd705ba](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cd705baf548c3c7ef00e1e1ca00d0d2871891395))
* **ui:** a new whiteboard note lands in the middle of the visible board ([d9f847d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d9f847d77a3744bfd11af9779d82078efa3b00ab))
* **ui:** a project with no docs offers New doc, and the hint no longer points above ([4a5606b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4a5606b8228256d38afd4bccb321900456f84328))
* **ui:** avatars wait for the signed URL instead of requesting the bare path ([147a869](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/147a869bcd55a46647cc1800864e26473486bc6a))
* **ui:** dark mode reads on the Notepad and Clips headers, the chosen chip and the company name ([3b9edf6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3b9edf6889c3d5f39995406206052c467cae0660))
* **ui:** eleventh sweep: dialogs follow the theme, buttons get their rules back, no brand on brand ([77eec60](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/77eec60f3cb8ce3426136e1c8d80a2a9c24fd9a7))
* **ui:** eleventh sweep: panel tabs, field names, archived lists, the task form, audit search ([8b098fb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8b098fb75216adf52bf82e7a75e482bcf30df146))
* **ui:** every avatar waits for the signed URL, in fields, goals, docs, people and workload ([7b0cae9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7b0cae96834cb49c8a2b4493bb67976e97debd0b))
* **ui:** every time of day follows the person's 12 or 24-hour choice ([7003975](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/700397542d3034638b8afe46a90221416e0654ea))
* **ui:** keep dropdown panels inside the window, flip left or up when out of room ([ce27d3b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ce27d3b1802b8bfda0c1414e127513eef672ef5d))
* **ui:** keep import count labels whole and fit the table to 318 px ([0d6d853](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0d6d853b35af25159b51c5e7507bc5cc9653d62c))
* **ui:** ninth sweep: empty lists, the rail at short heights, menus that stay on screen ([9c1f299](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9c1f2993be08b9c770c8aab5fedf180ef6c2828d))
* **ui:** ninth sweep: the audit log and the skill library speak in plain words ([da39463](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/da394630aea8f06cd9f204489f39520f66c71747))
* **ui:** quick UI review — seven small layout and theme fixes (task 089) ([15d2558](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/15d2558a89ea182d08f4e4e0c6d5b3ed55af9adb))
* **ui:** readable project letter tiles and an explained empty archive view ([31f27cb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/31f27cb02a08744799bd941b94871a534e69fcdf))
* **ui:** size the Team packs project search with two classes ([18cc91d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/18cc91dd32b8a259beccf72cc0243698d10949fb))
* **ui:** table group header separator, list-picker note gap, list Done by header alignment ([6fff65d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6fff65d4c440000be4c439b5d3e8c8e74dd6aa75))
* **ui:** task panel Repeat row keeps its label left at phone width and date rows lose the stray icon ([ba6aad5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ba6aad57792827abbc3d5352775159187ed63959))
* **ui:** task, dashboard and doc deletes say what happens ([1bbc019](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1bbc019674b9c3064b2f42dcee0977f599d1fa37))
* **ui:** text on a brand fill uses the on-brand token ([dc2a311](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dc2a311d84592d281788ff1efc08f260e88ef3b0))
* **ui:** the agent note in the mention list is styled by its own rule ([52746bf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/52746bf85019a4ae0d4d8359c938d454cffcd111))
* **ui:** the empty-screen button reads the row size without a fallback ([3a6ffcc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3a6ffcce60ced55b9ecc68cfe397f744bd6793d8))
* **ui:** the file viewer's thumbnails keep their light tile and border in both themes ([6bd8eaf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6bd8eaf9e27d624de726385e2956be4493544e4e))
* **ui:** the rail's More menu stays on screen in a short window ([7a198a6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7a198a672b67c64d1672420a24e60d618d14ed48))
* **ui:** the task panel and picker side sheets follow the route ([e0906d1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e0906d1934794337c189c734c468e5bb8bbe8239))
* **ui:** the task panel follows its own writes at once ([773957c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/773957c2579cff8f5056b3e14a2e88f1a5d6c0b9))
* **ui:** twin agents are told apart, your AI is named as the picker names it, health in plain words ([14a6eb5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/14a6eb5521165ac7b7da7ee9bb56118dd3cd3485))
* **views:** a grouped list keeps its counts when its tab comes back ([0fcfb6b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0fcfb6bcee8d8d47801b08e7abbee3e2b610598b))
* **views:** the Add view menu is placed again when its views arrive, without waiting for a frame ([250a8d8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/250a8d814e4e3b6bc0a55ab7972dc29567246025))
* **views:** the Add View menu stays inside the window ([ea05b5f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ea05b5f0778d4fe4ad37a0d2be534dbf4bf2ca7d))
* **web:** a session renewal a page asks for begins after it was asked for ([6d54a2a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6d54a2aa90d8ca913c46d53b7818e424bcc4dd05))
* **web:** forms put focus in the first box as they are drawn, not on a timer ([11bb4a1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/11bb4a1c8d0439031e08fdd7b220fff3136d7f97))
* **web:** four small helper bugs the new specs found ([8e3f192](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8e3f192a97ce862f9d166998c9c39e1032ba5e70))
* **web:** the Inbox and the AI Inbox read their list again in place ([103cadf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/103cadf0f16ff417039b49d04bb3a47f45a17114))
* **web:** the list, board and table follow the statuses of the project in the store ([ada418e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ada418e1fa1d83a888fc226a7670a9207e4c3fdb))
* word the new connector audit keys and accept the optional ask thread route ([8c0a016](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8c0a0162dc97f93442cfcb88d53d231aebb98220))
* **workflows:** a hand-over deadline counts from the hand-over, and a retry hands over again ([2b89acf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2b89acfbaf7475ae76a6e3af5220071a10509329))
* **workflows:** a role hand-over takes its task back however its step ends ([22890bd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/22890bddef2a897b873ac6bac05f90b1d85ede1c))
* **workflows:** name who a waiting run waits for instead of a user id ([3781591](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/378159149cd630b16b64377af521d029e158ef41))
* **workflows:** name who a waiting run waits for instead of a user id ([c8e861c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c8e861c51a58ebbf17c5e5c650c7bfae9e524c2e))
* **workflows:** templates say when they cannot be installed, and a skip cleans up ([d7cd2e7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7cd2e7af249fc6259c55405126d3130b5c7a5bb))
* **workload:** draw the panel's drag grip in --ink-2 ([d609a3a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d609a3a5cd9a3cecfbbd7b5fde48d1d359ce2dab))


### ⚡ Performance

* **access:** the open-rule checks cost the same however much a screen shows ([1f99d75](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f99d753aa982faac9266aecd242bd8880dae9e5))
* **connectors:** save a tool group in one write and log a lost chat grant ([7402f55](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7402f550550c476d88143001ede30a0943af12a5))
* **projects:** ask who may hear of a project together and space out the reads ([2268229](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2268229e5bcf2a552f9a97b291133faca7412e62))
* **timesheet:** index time logs by date and scope task filters to the range ([4041525](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4041525d6173f40e5d64fc1bf7089d23320226ec))
* **timesheet:** sum workload logged minutes per person and day in the database ([f9e78cb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f9e78cb4bbbe4e17a992027df2e32992824726ea))
* **web:** move the shell's dialogs, panels and sweetalert2 out of the first load ([8ee89aa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8ee89aae77d03285f02325acb0fcae4e28357c69))


### ♻️ Refactors

* **agents:** keep each group of registry entries in its own file ([1984474](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1984474aed2714d2c25481a959958877e06bf8cd))
* **agents:** keep the batched own-proposal rule beside askedFor ([06ebcb6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/06ebcb637e2a2c1bae05bc2accc0cf7c9ea5c326))
* **connectors:** remove the old google calendar and cloud storage paths ([d850ef7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d850ef760a2735294d52a46e0849755e25399bdc))
* **connectors:** remove the old slack bot paths ([22a20df](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/22a20df16181935efaaf6bb77ffc815a8c7d1e8c))
* **connectors:** the Slack connection exports only what its readers use ([222a082](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/222a0826454e7872537a18e92df67be063aa1d34))
* **custom-fields:** a formula's own field is left out of its names only when it has an id ([821f18e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/821f18ef5763fd2562fb094fde204202680a383b))
* **reminders:** the run of due reminders asks for an owner or admin once, on its route ([c075b1f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c075b1f86684bca33b6e7805177046c800ad9561))
* **web:** remove four components no file imports ([732cdb9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/732cdb935ce82c6d70b2c9ced6b93d5cac0b2aae))
* **web:** remove the unreachable tour panel and its ToursData store ([0ad7580](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0ad7580cdfb232c3bf93b64e20f9120b2fc2b6cc))


### 📘 Documentation

* **047:** benchmark job 7 needs two approvals today, and the cap that would make it one ([769ff8e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/769ff8e40a95d598029c8118da44b8af6f76e816))
* **047:** newcomer run 2 from the install wizard on path A ([d2778a3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d2778a368b82c9382d1595ca4a164f2f0995d124))
* **047:** newcomer run 2 on the connect path ([c16a2d9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c16a2d9a29a0195ddc35e46dfc1c19ed005be7db))
* **047:** newcomer run 2 on the connect path ([b5dff5e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5dff5ebd9427175386e2b6a57e8751d23bdad0c))
* **047:** the benchmark sheet names the pull request that closes job 6 ([2540c36](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2540c36866cee82ec6089e48dfcec19686b460cb))
* a guide to the first hour ([27580bd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/27580bd1ac7dfa50b608404847f74852b8adafd3))
* a user guide for working with your own AI app ([32cbb29](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/32cbb29516201e1f1eb6108fa3f6f95521a25f31))
* a user guide for working with your own AI app ([78d2985](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/78d2985e0b5a8c3ab355594d3b782b5e1800d709))
* add connect-your-AI guide and refresh the MCP agent guide ([6e9646c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6e9646c248c26623b381a2103d7c3b02d96f072e))
* add first-contribution guide and mark Gantt as shipped ([#1883](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1883)) ([c811e07](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c811e07b07ffbfe6ef333f7ee57663c66ae27d1b))
* add SEO, AEO and GEO metadata, robots.txt and llms.txt to the docs site (task 105) ([61e1afe](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/61e1afe880c2d782eccb6d710fb88a8dc8651a20))
* add SEO, AEO and GEO metadata, robots.txt and llms.txt to the docs site (task 105) ([abcad05](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/abcad059e3ea9615b69eee6648e18bc7643c52bf))
* add the agents and MCP developer guide ([8c31fd1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8c31fd15887581c93207820d1cdfe4080acf0cf0))
* add the agents and MCP developer guide ([ec04d29](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ec04d294e370bfc90ebd6efe81d70afa3c50f8a2))
* add the AlianHub documentation site (task 088) ([c70256a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c70256a6f23aad7e1334840a45fd117e04d59065))
* add the AlianHub documentation site, published to docs.alianhub.com (task 088) ([05ac0a0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/05ac0a03771dbd1b6c5c96c79199f27526a457b0))
* **agents:** how a plan's parts are chosen and made, and a new project approved in part ([2ababa5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2ababa567b14dc67a7aaa75e8a45175fff4af601))
* **agents:** it roles read field dates per task and set incident priority ([7618062](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/76180626a72457cdf78d297a9049d72365d812d3))
* **agents:** manufacturing roles state status limits, schedules and the dispatch handoff ([98bc57e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/98bc57e30d8494731e2918656d3a99061698d080))
* **agents:** manufacturing roles take work from the agent queue ([576b294](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/576b29407d97fe4f609cd187b27b0d8c9c607c40))
* **agents:** name the queue tools in each manufacturing tools section ([7e91ae1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7e91ae17b66c4e0168bef3c0f1f9f38eb55e8d7d))
* **agents:** role playbooks for a manufacturing company ([2a91e70](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2a91e70556ef2bb2f47c751e8bda28877c22bfd0))
* **agents:** role playbooks for a marketing or creative agency ([40c9d7a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/40c9d7a1e243e60dcd426278b296d257e52b5bae))
* **agents:** role playbooks for an it company ([56f7eac](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/56f7eacac9ee68681c85f7962db710da205604fc))
* **agents:** role playbooks for clinic administration ([5a138f1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5a138f14298623af5af50a36768050d1de53b0f3))
* **agents:** role playbooks for construction ([a9a60a4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a9a60a43633c0c5be684641ec96ba3401bbe7046))
* **agents:** role playbooks for e-commerce and retail ([777ac1c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/777ac1c515116e273bb93b7b061b99dee4ff8b58))
* **agents:** role playbooks for education ([6777320](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6777320d844d84bd457abdda2dc1fd4d868f68a2))
* **agents:** role playbooks for professional services ([ccc56ed](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ccc56edc447751b081be9c2ec11b5e956ef3c7d9))
* **agents:** the guide lists all eight company blueprints ([1346aea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1346aea04fa2691c3d0f5ec0f418e60be0e9aa81))
* **agents:** the guide lists all eight company blueprints ([4b43c5d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4b43c5d5acab0bfe10f2af7eefb8bc3ef0d2ffb9))
* **agents:** the roles the blueprints named but had not written ([51ac781](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/51ac78122c862d6138ae320471ecee1cdb9e4490))
* **agents:** the roles the blueprints named but had not written ([a465c4b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a465c4ba61123048c339a507fd37443835af8b8b))
* **agents:** the thirty-fourth batch: playbooks for five more industries and the team packs guide ([9657e74](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9657e746de785cff7a5af178397a937e249d1bb1))
* **ai:** measure AI-1 again, three runs each, on build 852 ([c048bdd](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c048bdd68e98c40ae0f4050044f0ea07f5d2d8d4))
* **ai:** measure AI-1 again, three runs each, on build 852 ([64f12d5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/64f12d5eefb64a06d7fa1b7da298c9facd72d7e7))
* **ai:** plan for AP-490, the wider project setup and the workspace agent ([96ca907](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/96ca9076a9d953a91a0efa5e7299d5d2e273e093))
* **ai:** plan for AP-490, the wider project setup and the workspace agent ([29a30f7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/29a30f7bf96c541ae601d5a6462e5ee1beab87e6))
* **ai:** the AI row names the gaps fixed since run 2 ([d17bdaa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d17bdaaa3b1ff6aac68714ff95f7e46082a8cf26))
* **ai:** the first newcomer run, an AI newcomer on path B ([57bef22](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/57bef22c88bd91d6df9868b1dd88064ea418014a))
* **ai:** the first newcomer run, an AI newcomer on path B ([19468d6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/19468d6bb3ff518c4135573a2618a9f0481a5640))
* **ai:** the scorecard's AI row from the two measured runs ([11d4233](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/11d4233a8e0b324b397618a90b922117803c96af))
* **ai:** the scorecard's AI row from the two measured runs ([6083d71](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6083d7148a232fa27fd4fa04459093eeac04a359))
* **api:** describe 113 routes in the API reference ([d7d794e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d7d794e67475c2f7e158726a913bd6d6db251658))
* **api:** describe 113 routes in the API reference ([c0aab1f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c0aab1f37a426622b1088691115f1ac4171e4276))
* **api:** describe 120 more routes in the API reference ([a1df976](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a1df976b7bfaf2d9dfc36599e6eb7caf7537b45d))
* **api:** describe 120 more routes in the API reference ([260147c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/260147ccadb86c0e36ef9b684e78802febcada1c))
* **api:** describe the goal, whiteboard, template, comment, import and agent routes ([8a50c7f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8a50c7f7e6c91ff5adc203b22a64bf25b891b997))
* **api:** describe the url the tracker handshake answers with ([ba75afc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ba75afc215056e427e168cc183b214b00583addd))
* **api:** regenerate the API reference after the cloud merges ([b28168b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b28168bfe93ec2690920332c0870ce9bf62a38e1))
* **api:** the beta log and the API reference at build 772 ([c901008](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c901008e65f00d9919014424ca8b1a1c980f1629))
* beta log from v14.42.0, to build 7 ([94f7843](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/94f7843ea469b014f3544c821becdb7e54206d4e))
* beta log to build 11 (15.0.0-beta.11) after PR 1877 ([20a3269](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/20a32695f4c09dc56473e3f0e5a751a9606c7d37))
* beta log to build 11 (15.0.0-beta.11) after PR 1877 ([13fa8ea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/13fa8ea98b323f12a58d007b980a48094e4e6c65))
* beta log to build 13 and API docs before the v14.47.0 release ([ac55c28](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ac55c289c0e4079a68d9cf59bff2c14afec61082))
* beta log to build 13 and API docs before the v14.47.0 release ([7578c53](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7578c53efda1e0812f2d92ea248f60083605f82e))
* beta log to build 17 (since v14.43.0) and refresh the API doc ([296f205](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/296f2057a9a90d8a61b490740bdc9a7faaa32596))
* beta log to build 17 (since v14.43.0) and refresh the API doc ([a3b255f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a3b255f73217da8b8069b30f37c3a44ead8dc03a))
* beta log to build 17, api doc, task progress for 092, 093, 102-105 ([89f9e5e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/89f9e5ec77e6ea1064a461731dcfd91bfa11e37a))
* beta log to build 17, api doc, task progress for 092, 093, 102-105 ([90b56f8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/90b56f8df8eeef6fcdc850ce7fcd36543ba7b771))
* beta log to build 2 and close task 051 (demo login) ([f93418a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f93418abcfa892b6bdbdf42d08366826e9911e81))
* beta log to build 2 and close task 051 (demo login) ([5de9215](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5de921512599084a1d6a7ff379583e9d5ee111e8))
* beta log to build 21, api doc, task 091 progress ([73b45a5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/73b45a55bd06dd216ab7a13fb32933b33e887cc1))
* beta log to build 3 (14.48.0-beta.3) after PR 1861 ([c0fa2fb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c0fa2fb8e877d989441b2f09fd028ce0d4e5876f))
* beta log to build 3 (14.48.0-beta.3) after PR 1861 ([be3829e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/be3829e6a73ffd48728857e86ee238a464011845))
* beta log to build 3 since v14.46.2 ([7d3beff](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7d3beff9061dfac0d84c2ac09d3a20f1f50df7cb))
* beta log to build 3 since v14.46.2 ([f6c5b4e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f6c5b4e66a3ed028c0433888c19457972fa3cdea))
* beta log to build 6 and record the Claude connector fix in task 018 ([f414773](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f4147739a8c873eb3393664ba12db6cdf0ff4298))
* beta log to build 7 (since v14.42.0), api doc, task 091 progress ([3ebd63d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3ebd63d2e56f15897a4860eb0c9c1434017e9140))
* beta log to build 7 and close tasks 052 to 054 (industry demos) ([5d37913](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5d379133fcbca489404043d48e50359b42680d91))
* beta log to build 7 and close tasks 052 to 054 (industry demos) ([f3cd8f1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f3cd8f1ac4ef8e78b4447c063e267f22fd08dcd2))
* beta log to build 7 and record the merge of task 057 ([b3bd04a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b3bd04a240d8f717af75b8fa8dadfcb8f7ceaee3))
* beta log to build 7 and record the merge of task 057 ([15ba9f1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/15ba9f1727517422cd971f872025826f2056e3ac))
* beta log to build 8 and record the Claude connector fix in task 018 ([b189b15](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b189b15f722700243c0899042130fd6b20f84ea6))
* beta log to build 884 and API docs for the generator and Workspace Guide routes ([1cffc83](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1cffc83cf8f51ed8580d1f2611b4a576c7f2d0df))
* beta log to build 884 and API docs for the generator and Workspace Guide routes ([0d11d1b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0d11d1be0b4c5a44657810bf4141bb5651397352))
* beta log to build 9 and record the merge of task 058 ([3fae80f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3fae80f78904de5a4f81cd6e79e81216367ae7ba))
* beta log to build 9 and record the merge of task 058 ([c57c837](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c57c837ec7a139dd635240df32c1654bcb8a93c6))
* beta log to build 9, task 091 progress ([e78b41e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e78b41e717b35a7c19ae66b2b08c27b4bbfec8b2))
* beta log to build 9, task 091 progress ([d79b6f2](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d79b6f244014acb2c3b6979ac21d0c97643364f0))
* beta log, API docs and marketplace progress after PR 1898 ([ee5002c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ee5002c9bd31411ad88c0a495f2ffb6f78460b65))
* beta log, API docs and marketplace progress after PR 1898 ([ca5c9a0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ca5c9a01bea0ae6f40397eea1e50e309c0d42119))
* beta log, API docs and progress for builds 836 to 852 ([daf1aff](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/daf1affea0d4569cb0e5a8aee6267aad7aac8d5d))
* beta log, API docs and progress for builds 836 to 852 ([5c074d3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c074d3e46e9d5fae0cd42585e2f0d656e07e5ec))
* beta log, API docs and progress for builds 853 to 861 ([1a01f25](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1a01f25f8c307bdf78c28554176527f16e471fce))
* beta log, API docs and progress for builds 853 to 861 ([3c9fb9d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3c9fb9d9e11df2aff1b5697b986c82d6dd18ebb5))
* beta log, API docs and progress for builds 863 to 866 ([641297c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/641297c4ea3930149a4f587273463bf6b10b8bdb))
* beta log, API docs and progress for builds 863 to 866 ([87993c6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/87993c664559a2cd311a3cda4cba0ad8089fa3f0))
* **ci:** name the AlianHub VPS as the tracker downloads server ([24a9362](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/24a9362f6ea0a3d195565850827b775601bf158e))
* **connectors:** document connectors and the integrations split on the docs site ([4a2dd57](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4a2dd57693499b804a0014de7489d7e3eae3ca32))
* **connectors:** document connectors and the integrations split on the docs site ([ea72766](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ea727660a1c27e5f6b8859e21ee8e8e4955b06aa))
* **connectors:** note pending reads and their slot on the run schema ([3db22b5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3db22b559d1a43dfd1852dea7b79087eb461f32d))
* **connectors:** the Slack bot is retired by migration 081 ([9e33007](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9e33007dcab7699ddadfb86556ef0b28402b21c3))
* **contributing:** fix Code of Conduct link ([9621c99](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9621c9984bd6a1fc53eea717e973b00eefbe19a8))
* **contributing:** fix Code of Conduct link ([9138654](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/91386542f725b0c122aa1e50683aa8df8d035409))
* **demo:** drop the note that inline-queue approvals hang ([bbbc80f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bbbc80f40f7b3124b953e72c9205dfe8ea010eeb))
* **e2e:** update the flow coverage and the fixture list ([00a1217](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/00a1217f1cfa17aeffc629fcafbe49a79d3074f2))
* **env:** the example file follows the tool list ([1ea8442](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1ea8442cfaf48ea9f3aa0740992c82cd86fa19c3))
* **guide:** add time, docs, chat and people chapters ([99ed504](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/99ed5049014eb50a30711dea85dad8e62d2d57ac))
* **guide:** add views, custom fields and rules chapters ([1a36718](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1a367188c68b7fd4dd42a2e7faf93d8b7c25cec0))
* **guide:** group roles by team, describe team packs, no model guess yet ([d897619](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d897619dca3b158002b989bd589c32d5a3e960c6))
* **guide:** name all seven blueprints and the prefixed roles, drop the stale [#1585](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1585) note ([bed29b5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bed29b5bbadde6f07099f67f910053672fa8acc8))
* **guide:** team packs and role agents ([5fba33b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5fba33badab58542fddf43dcbd653b53429c94cc))
* how many locale keys wait for a translator and how one is cleared ([e6b179a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e6b179a1529ed09855e8293ac6ea0b72441e16e5))
* **list:** explain task type status shapes ([8a5e5c5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8a5e5c52b7559c8d22839b9bd86b87191f2358ed))
* **list:** explain task type status shapes ([2c5992f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2c5992f4cc41d8b11e873bda8bcb66d2bf25fdd7))
* log build 3 in the beta log ([448d5a3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/448d5a389e23e0a68f460f0fae868c133cfac9a4))
* log build 3 in the beta log ([0c2ac19](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0c2ac19ec3c56c21fd78da5f616f5097b26f9faa))
* **mcp:** tag.create and the tag, priority and field filters of tasks.search ([f3112f1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f3112f12fb8bc0408eec92fd03c0a7623e4d3a91))
* **mcp:** the ai tools are on by default, and how to turn them off ([ee9aad4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ee9aad41a47ce30bd242dccf8085feb0352c723b))
* **packs:** measured run of the Manufacturing pack on build 852 ([0b88269](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0b882694834269015ef678c257c1d164b11c35f6))
* **packs:** measured run of the Manufacturing pack on build 852 ([a31e5bc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a31e5bcdda3ab604d383d192ef2ad54e4f181a59))
* **platform:** document the platform API of hosted instances ([3328368](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33283688e4e8bb52e85baa4306b11e7c4cb325d5))
* **readme:** a product landing page layout ([13733b3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/13733b3a379433eb8a28dfae77c54882290714e8))
* **readme:** a product landing page layout ([7035ed9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7035ed9f43ab88705f6563087969b67790c92125))
* **readme:** add light and dark screenshots, requirements, upgrade note and what's new ([#1657](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1657)) ([0895fc3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0895fc39ddcd158ffdd270c4fa3df47e998251d1))
* **readme:** add navigation, a feature grid, an AI flow diagram and collapsible FAQ ([#1655](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1655)) ([b4dbdb7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b4dbdb7b0e6b3bba0059d54dc2ff66a46735f467))
* **readme:** describe AlianHub for search with features and FAQ ([7c0f122](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7c0f12252e6a6a1a04e101d24a76e05f0d5a532d))
* **readme:** describe AlianHub for search with features and FAQ ([b242a82](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b242a82f3b9ef5ae86881ff13ea950d8deb7e6d3))
* **readme:** lead with AI and add an AI section ([97d0f78](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/97d0f78ccc2e5c228adb98efeb063d9b8632a326))
* **readme:** one workspace for every team ([9701d94](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9701d9477dac9bee87738f551029fc897ec78818))
* **readme:** replace the old screenshots with the current app ([2cd4a26](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2cd4a26c5c7105b8e7ec23865562882c6bf5a7ca))
* **readme:** replace the old screenshots with the current app ([a8d233a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a8d233abbf10adae29401ebdd625fde4cda3d0a3))
* say what the ah_ws cookie holds, how long and how it goes ([69eb13c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/69eb13c44b590628ccdb906c99bcd8f5927bf05a))
* **settings:** document the Install app option and add task 109 ([d1321d1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d1321d178c1615c9d1eaf6bcb43002890d1f9b51))
* show a Try the live demo button in the docs header (task 088) ([67f2aa4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/67f2aa4ca0fcd1b039c40cc6c9347120cf50fb71))
* **task-107:** record the executive dashboard's live reseed ([8f1dbb1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8f1dbb124935fdbb2bd641db01ca7fbe1ac92168))
* **task-107:** record the live reseed and the stale-server caveat ([7569c12](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7569c1230d241a562b1c3cf2f1d69dc97d643b01))
* **task-107:** record the local-server proof against the shared DB ([1ef674f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1ef674ffc89c9357ef82edf579e9ea797218eb4e))
* **tasks:** 061 Google and Dropbox research matrix ([#1732](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1732)) ([bd43348](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bd43348e608209799c5f6401e4a89e99794d19d9))
* **tasks:** 062 new connectors research matrix, ranking and Gmail CASA ([#1733](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/issues/1733)) ([06eea1d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/06eea1def274c25f76dc38144b27aa0fb0f3c825))
* **tasks:** 074 checked against real Slack; last box ticked ([e5cbf23](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e5cbf234c7c940e9c6269fb16573cd9146651a56))
* **tasks:** 074 PR body heading names both merge fixes ([9d4e9c6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9d4e9c63608e4d4aac70ace587120d1bee2251f0))
* **tasks:** 074 PR body reports the real-Slack check ([b5378d3](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5378d3bb9d14fd11654dc24b76a0ece9f6fbbd7))
* **tasks:** 074 PR body says what the real-Slack check covered ([752514d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/752514db9c92746957eb641cba1cedb623d4ab92))
* **tasks:** 074 PR body tests are the post-merge runs ([d82543f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d82543f7468dd48add0809e524416d4ba60b3ac4))
* **tasks:** 074 scope changes confirmed by Prinsa ([ec594b6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ec594b6210ff64846bcf84c1c9520181b650e329))
* **tasks:** 074 tested with 072, and the PR body ([3ec137d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3ec137dac5074f79904f498d1fc28a53c3a0d134))
* **tasks:** 074's open box says what the 072 check covered ([0b7093e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0b7093ec09d8277d36ead66fd9a1c5d1ae754d1a))
* **tasks:** 082 progress, both PRs open ([94236c7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/94236c738df2dadcfabc97b4f698b28d3022a8ff))
* **tasks:** 083 blocked on the quarantined SES user ([959603a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/959603a1e49844a676e11ef543634bc9276a6311))
* **tasks:** 083 real SES sends worked ([fa6706b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fa6706b0dbd7aa11f842ce4cf93ab9a1f355b584))
* **tasks:** 087 moved onto staging ([aafdb9f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aafdb9f9ea8bb5b12e8ad68a38ad5a2d41d0648e))
* **tasks:** 090 finder hosted locally, end-to-end through it ([2de03bf](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2de03bfa0b019879ab3aa79510068a06c3064dd6))
* **tasks:** 090 tracker sign-in finds the workspace ([c2af5ea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c2af5eaa530ea7d3935753ce66d8b62ffc205e67))
* **tasks:** 097, 098 and 099 are active ([eef5783](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/eef5783ed69edc4edb64bbbabf1a0d913249ac41))
* **tasks:** add 074 and plan m2 on route 53 and wasabi ([b94b25e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b94b25ef97507ab625e3882d70dc386942521d7d))
* **tasks:** add 074 local docker host and record its build ([e22827d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e22827d46f34c3c944a5cac85be7abf52ee080a4))
* **tasks:** add connector provider contract for task 063 ([7e4fd8a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7e4fd8a93ea0316ad91292c5d0dc6a59d237249b))
* **tasks:** add task 056, PRD for personal app connectors ([5af2467](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5af246723094ac93047f4b0ed4111b97f6c5920c))
* **tasks:** add task 056, PRD for personal app connectors ([fa1f4a5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fa1f4a514ad0b0054566406af31a57c0b767d232))
* **tasks:** add task 080, cloud plans choose their server ([4190738](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/41907388048ec7e3bf1de3e150e798f9155b6014))
* **tasks:** add task 080, the cloud catalog editor, as done ([36b9df7](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/36b9df745965983df4606d98789322fb2e7675ad))
* **tasks:** add task 080, the cloud catalog editor, as done ([9a2c446](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/9a2c4464e9e4b2f6d887b08b11e3a58b6207f069))
* **tasks:** add task 081, cloud plans choose their server ([d10b094](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d10b094a72c900673688fa2e54e94d00e873b2a6))
* **tasks:** add task 082, Amazon SES mail everywhere ([5f1d62c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5f1d62ce362f39068ae4382b2b5f5427d88581b5))
* **tasks:** add task 082, cloud orchestrator hardening ([d292e00](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d292e0070a4713d34912a113a9bd8f60a5a819e0))
* **tasks:** add task 082, cloud orchestrator hardening ([8d18fd8](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/8d18fd802345b4806029870ef686c3418354a635))
* **tasks:** add task 089 quick UI review ([46044df](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/46044dfa7f1d04b1a53efc769a8cfc62d7a4cf94))
* **tasks:** add the task 089 review report ([2beee90](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2beee9080e66a36e2052b2a5775e29f501f96944))
* **tasks:** answer the open questions in the task 056 PRD ([10c7721](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/10c77219cd5d3a8dce590ab03c7a0f232431a3c6))
* **tasks:** builds 804 to 806 in the log, the API reference and the 047 progress ([3a2ee7f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3a2ee7f30f369b8c4adb139ebf7c893547587d19))
* **tasks:** builds 804 to 806 in the log, the API reference and the 047 progress ([1f7e837](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1f7e8378cebf3d48730c367b782c32bb6c3fa7ca))
* **tasks:** builds 807 to 810 in the log, the 047 progress and the handoff ([dfee743](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/dfee7439513bd9cfc04f3fe0a7141d9c78290641))
* **tasks:** builds 807 to 810 in the log, the 047 progress and the handoff ([98f7e8f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/98f7e8f0bbf6b413c55398a9bf1ca803c630198c))
* **tasks:** builds 811 and 812 in the log, the API reference, the 047 progress and the handoff ([43ecfc4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/43ecfc438085e7b4c27dd1d9ec2b94001f5e00b9))
* **tasks:** builds 811 and 812 in the log, the API reference, the 047 progress and the handoff ([ff1a044](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/ff1a044468c0601024f7726cdad96cc7e7c3384f))
* **tasks:** builds 813 to 815 in the log, the 047 progress and the handoff ([58087fa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/58087fae9fee9e6a5f73a6b518ce90740ed9f7f9))
* **tasks:** builds 813 to 815 in the log, the 047 progress and the handoff ([b190cca](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b190cca59998dac22499c805f9917cdf0238a480))
* **tasks:** builds 816 to 819 in the log, the AI-1 results and the 048 plan ([86b9721](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/86b9721297fe01519397dd4b5044c75d6b7ea690))
* **tasks:** builds 816 to 819 in the log, the AI-1 results and the 048 plan ([7f32aea](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7f32aea398434b6312fddbb9009ce080ad893476))
* **tasks:** builds 820 to 822 in the log, the 047 and 048 progress and the handoff ([a2f1774](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a2f177454fdccfc30ca1d25bba1a4ed97c277e54))
* **tasks:** builds 820 to 822 in the log, the 047 and 048 progress and the handoff ([03a0aec](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/03a0aec7689fbd9422c9528b4c4bf8da035c9bcb))
* **tasks:** builds 823 to 825 in the log and the API reference, 048 progress and the handoff ([6b8d6c4](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/6b8d6c490317c2835b8d1e68105539e40c91189f))
* **tasks:** builds 823 to 825 in the log and the API reference, 048 progress and the handoff ([55e532a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/55e532ac1be6abb80077c73e494ee12b75f54366))
* **tasks:** builds 826 to 833 in the log and the API reference, 048 progress and the handoff ([1fc6b85](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1fc6b857cc4ca70802373944e489629582514807))
* **tasks:** builds 826 to 833 in the log and the API reference, 048 progress and the handoff ([98672f5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/98672f5e207478e5b9c3cd54bfc4534f37db4aea))
* **tasks:** connector plan v2 on the built module ([45c64e0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/45c64e0b13476735b04d3747400148a41d0a2f23))
* **tasks:** connector v2 tasks built on the transport branch ([e633948](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e633948f2943a8cfb895d0501934c0c87db0a802))
* **tasks:** correct 091 progress against code, tests and the live feeds ([fe7ef0c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/fe7ef0c6a9aaeb6df121b8fca548fc3905ce11a5))
* **tasks:** keep dns on quic.cloud and record the wasabi names ([104ad67](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/104ad6770096159cd478593e33253533b52515d8))
* **tasks:** keep the 046 working notes out of the repository ([3bac7eb](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3bac7eb6cd5c51f4c61bb7692a5796d20d59048b))
* **tasks:** log the local review of task 059 against the demo database ([db15068](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/db15068a33d10849e170a74000d96480ec673e94))
* **tasks:** official connector logos replace the initials (101) ([1097db6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1097db61fb32010693bbedaa9d1883140188e001))
* **tasks:** plan AlianHub Cloud (060-073) and start M1 ([e6ac229](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e6ac2292e40c6448ae86210e3ce3ff4fa2155240))
* **tasks:** plan m2 on route 53 and wasabi and record its overnight build ([bdfa3c1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/bdfa3c124688cea47b4b55b19b58bb05e99884bd))
* **tasks:** plan the AI-run wave ([c972533](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c9725337114639514919d83d0e2b3800afe4f09f))
* **tasks:** plan the high-severity dependency fixes as task 123 ([786fd7d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/786fd7d14fc98d1601c4e255d89b85583b85d68d))
* **tasks:** propose answers to the open dead-end questions ([083d793](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/083d79329d24e85ac1eaa6d8aa8bd1b1f9065d3d))
* **tasks:** read the AI benchmark sheet against today's tools ([177a596](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/177a596e5bf1c757fdf8eb1f209cc36b1859464e))
* **tasks:** record 061 progress and decisions ([c6b8100](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c6b81002419fd5f2a23775b083a320f4ab8e482d))
* **tasks:** record 062 progress and decisions ([a435914](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a435914da63a1fd9d6fad8c5abe74409cdd59c84))
* **tasks:** record 063 progress and decisions ([33f309d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/33f309df5cff7714e005c2701610828912f6dd19))
* **tasks:** record 064 MongoDB test results ([2adaeb1](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/2adaeb1b95dc32d66c1e293467057714805b685e))
* **tasks:** record 064 progress and decisions ([3d42609](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3d42609e74e202b75e948eb2be60f2a2c7afcecb))
* **tasks:** record 065 progress, decisions and what is left to run ([f4cc12d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f4cc12dfc6417e03ef5ea384853d2d134389dc3f))
* **tasks:** record 066 progress and the tracker release checklist ([5c00b3b](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c00b3ba5e3c93d3c468d7c52b656ce446ec3013))
* **tasks:** record 086 test results and follow-ups ([47e401d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/47e401d9c003c26338bfb31661e297752d3da049))
* **tasks:** record M1 and M3 progress; start 067 and 072 ([7a8c60a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7a8c60a1d04e6672c89fe62d14f38b8f71de5637))
* **tasks:** record task 127 checks ([840a4dc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/840a4dccee56ce4ba1245dc2cb3c23cb84617c90))
* **tasks:** record the 062 lastSeenAt fix ([f16d477](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f16d477181377b80bd8132bf47bf9a2e618ce891))
* **tasks:** record the alianhub-cloud repository on github ([56ff83e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/56ff83edba6f9e262466751d99d0482962e6f66f))
* **tasks:** record the staging merge and test results for task 060 ([5c0160d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/5c0160db3c6cf1442ab4ae943b5ff2442eec7f44))
* **tasks:** record the tracker CI fix and beta.2 release for task 091 ([93e080d](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/93e080d1daf852340c571115b3f54d6e84e2120a))
* **tasks:** record the tracker CI fix and beta.2 release for task 091 ([4320456](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4320456b599c6bf0c31f44eeb0e61cc02c442b80))
* **tasks:** record the v14.47.0 release in tasks 108, 109, 115-122 and installation-fingerprint ([93a5fbc](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/93a5fbcb40248c3a9f2bed7de1bafdca1ddbcf37))
* **tasks:** record the v14.47.0 release in tasks 108, 109, 115-122 and installation-fingerprint ([1960d3a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/1960d3af2a7d9e70aa97c54e4e604bb91b4069db))
* **tasks:** record who may read a connector approval card ([0461624](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/046162421a3b625ef76cc86f3365ca9a0939537a))
* **tasks:** renumber cloud plan servers to task 081 ([a35912e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a35912eb2ff5bbec8aa5dd7cb04b794134ce8290))
* **tasks:** renumber the tracker finder task to 091 ([823748a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/823748ac279aa3b2a160af4ccf446dc86939813a))
* **tasks:** second benchmark run on build 754 ([a51be65](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a51be656133d259b83bd7dec952f81b1fe9c36af))
* **tasks:** settle open points in connector contract for task 063 ([d3961fa](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/d3961fa4dee19ced0aaefe4aebb8558b33e6a995))
* **tasks:** split task 056 into sub tasks 061-077 ([e5e0fb0](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e5e0fb0f78f55251ea085540ae582dc2e02e42f8))
* **tasks:** split task 056 into sub tasks 061-077 ([76e4660](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/76e466096169e52c0a9f6b9405bdba9c3d9c626c))
* **tasks:** split task 056 into two independent tracks, beta log to build 14 ([09b7538](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/09b7538e3fa30ffcc89785c7a4970dc6c159c32a))
* **tasks:** split task 056 into two independent tracks, beta log to build 14 ([3f2d247](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3f2d2472e289f1545698c974f2faf8f32637362d))
* **tasks:** tell connectors and integrations apart (056 v2.1, task 106) ([b943517](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b94351797355241a9cc1988c268f03b7810ab1ed))
* **tasks:** the 046 and 047 progress, the hand-check sweeps and builds 759 to 766 ([c21191e](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/c21191ed92a53c523bc6e2f05fea083ea3b40c22))
* **tasks:** the 046 progress, follow-ups and handoff at build 758 ([3220d81](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/3220d8188b66dd0a104a7ac8cf59e188cca59f76))
* **tasks:** the 047 log gets its own heading for 3 to 6 October ([0fb6ba5](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0fb6ba5d9dedf68302c6bcf3f8751632e9331a82))
* **tasks:** the 047 progress, the API reference and builds 767 to 772 ([57f13a9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/57f13a93ddc93a68d84af173b70ccd5021f68ba6))
* **tasks:** the 047 progress, the API reference and builds 773 to 803 ([4952349](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/49523499f06bca2300d2c01227c70c2b602af5ac))
* **tasks:** the 047 progress, the API reference and builds 773 to 803 ([cd6e569](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/cd6e56905f2144e9da1e25980885f1c0706c4452))
* **tasks:** the 047 progress, the benchmark gaps and the handoff at build 772 ([0437f30](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0437f30c539b79e538750224577854a37236c5a1))
* **tasks:** the AI benchmark sheet and the newcomer test script for 047 ([e520b53](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/e520b537f4d5e878bcac2e24a7b980d8cb11144c))
* **tasks:** the AI-run plan follows the pull requests merged in batch 3 ([546b110](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/546b110046a585c628f551325897181a5f3080c3))
* **tasks:** the first measured run of a team pack, and builds 834 and 835 in the log ([0a9be2c](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/0a9be2c245ba1716a868afc93235d510c61d8f10))
* **tasks:** the first measured run of a team pack, and builds 834 and 835 in the log ([7fc5aec](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/7fc5aec6aefc67a973f8fed14adaa84606302737))
* **tasks:** tick 065 checklist and note the hardening fixes ([a95b65f](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/a95b65f233ae2b1fdce06f74a7a1eecc0e7d63a1))
* **tasks:** tick 066 progress — committed, base-synced and pushed ([784706a](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/784706a55714541d79987b41c37da8ed44f9354e))
* the 046 and 047 progress, the API reference and builds 759 to 766 ([4a955e6](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/4a955e6bfed211b800cd3a5f244d4e567ff809ae))
* the dead-ends audit for 047 S-5 ([aec1d23](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/aec1d23a0ab6c4d68b52b035b68a6fa795fecde0))
* the docs pull request regenerates the api reference after route changes ([b522479](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/b5224795b317c5032c8c1e745e5ff16b9b40945b))
* tick progress for installation fingerprint ([f9fa6f9](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/f9fa6f9a8d5ca89f7577bd416b91f8591a1d6a81))
* **workflows:** the hand-over deadline and retry in the readme ([45ef610](https://github.com/prinsadekivadiya/AlianHub-Project-Management-System/commit/45ef6107a64457a2e4292bac3ed6b05bae117302))

## [15.1.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v15.0.1...v15.1.0) (2026-12-14)


### 🚀 Features

* **plugins:** add App Marketplace with plugin architecture and PDF Tools ([d250c53](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d250c53b7e17401bab0f0022740f9ca33f2cd7c1))
* **plugins:** add pin/unpin toggle for sidebar plugin placement ([d2c708e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d2c708ef992f22e17ec9a57e9f963126a1c85f8f))


### 🐛 Bug Fixes

* **deps:** sync frontend lockfile with pdf-lib dependencies ([2784951](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/278495125a48a1885bfb0663a4819616f5bc1fb4))
* **plugins:** add pdfTools to nav IDs and MCP_TOOLS_PDF to settings catalog ([80d753b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/80d753b1131c942ae39415b958c08be3e44c730e))
* **plugins:** resolve all CI test failures for marketplace + PDF tools ([0d09790](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0d09790f8584c9b9e3b001bc6197876dae37d376))
* **plugins:** resolve merge conflicts with staging ([d6493c9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d6493c9037f700c58b0c19afdb371e39811ea308))
* **plugins:** simplify pdfTools icon for better sidebar visibility ([f969179](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f9691797a4ea65c7d3c66985ab2f391a28048296))


### 📘 Documentation

* beta log, API docs and marketplace progress after PR 1898 ([ee5002c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ee5002c9bd31411ad88c0a495f2ffb6f78460b65))
* beta log, API docs and marketplace progress after PR 1898 ([ca5c9a0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ca5c9a01bea0ae6f40397eea1e50e309c0d42119))

## [15.0.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v15.0.0...v15.0.1) (2026-12-11)


### 🐛 Bug Fixes

* **projects:** split project details into Overview and Setup & AI ([ce6671e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ce6671e22b5adb2e393da3a85283c76a65e76a0d))
* **projects:** split project details into Overview and Setup & AI ([d7f5eb9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d7f5eb92c00318a1a42f1cf8f1261e000a707ac8))
* **projects:** stop the toast loop when switching workspace from an open project ([c9317ab](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c9317aba9adafa93ca21fea360e828921a7286ff))
* **projects:** stop the toast loop when switching workspace from an open project ([5624844](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/562484411d7f74642e9bc762a899fb717a5cb35b))


### 📘 Documentation

* **contributing:** fix Code of Conduct link ([9621c99](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9621c9984bd6a1fc53eea717e973b00eefbe19a8))
* **contributing:** fix Code of Conduct link ([9138654](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/91386542f725b0c122aa1e50683aa8df8d035409))
* log build 3 in the beta log ([448d5a3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/448d5a389e23e0a68f460f0fae868c133cfac9a4))
* log build 3 in the beta log ([0c2ac19](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0c2ac19ec3c56c21fd78da5f616f5097b26f9faa))

## [15.0.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.47.1...v15.0.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* **connectors:** the Outlook connector is removed. Existing Outlook connections are closed and their tokens retired by migration 091; members remove the app at account.microsoft.com.

### 🚀 Features

* **connectors:** add new MCP connectors and a Your connectors page ([5d8e92e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5d8e92e72871eb8752faeead2a8770d3547d3c3c))
* **list:** use a diamond shape for the status indicator ([c14ede2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c14ede2fa92dea81890c5666c082110b32298fc6))
* **tasks:** open tasks in a new tab with middle click ([#1876](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1876)) ([1669723](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1669723b65e0cdb984322094af7ac8cb680fdcaa))


### 🐛 Bug Fixes

* **connectors:** answer the review of the new connectors ([6bec6ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6bec6ace00698c6fb013bd226eb112ffb38191ce))
* **connectors:** pass CI for the new connector routes, keys and pages ([4954805](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4954805b62e39974a1d577ac527f6a2fa6bba36c))
* **connectors:** remove Zoom and leave a late sign-in answer to the window ([eb8b722](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eb8b7225ca92c417cd9fbdc7216b7d61c5053280))
* **connectors:** renumber the connector tasks and require a secret for a new client id ([27ccc0a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/27ccc0a201785a1e06c0fff9f9d80a380b325772))
* **connectors:** retire abandoned sign-in addresses and finish the Your connectors page ([c1e64f5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c1e64f5da8672ffae1d0c7b03274f47046df7ddf))
* **db:** put the database name before the options in MONGODB_URL ([4f09e5f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4f09e5fc29ed33ff17b2bbebb2ce2d7eeefd97b9))
* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([8476b84](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8476b843166ba3a7bed5f58aea89e229a361313c))
* **deps:** clear the critical npm advisories on staging ([924c12a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/924c12a44d50643e92bc7890fd684db0b53cd97b))
* **deps:** clear the web app's critical protobufjs and websocket-driver advisories ([abcdb56](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/abcdb56155aaf0d9f5731f21c17ee2cc022d7835))
* **list:** configure status shape per task type ([bb64551](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bb64551f05bb4d692b984e4cef9326f07d0fd945))
* **tests:** accept any major version in the version smoke checks ([314a1f6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/314a1f603329f70881c6230edb2cb37660226672))
* **tests:** accept any major version in the version smoke checks ([2767c19](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2767c191764e9cd7ecbdeb1064e09d6d1512fdf3))


### 📘 Documentation

* add first-contribution guide and mark Gantt as shipped ([#1883](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1883)) ([c811e07](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c811e07b07ffbfe6ef333f7ee57663c66ae27d1b))
* beta log to build 11 (15.0.0-beta.11) after PR 1877 ([20a3269](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20a32695f4c09dc56473e3f0e5a751a9606c7d37))
* beta log to build 11 (15.0.0-beta.11) after PR 1877 ([13fa8ea](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/13fa8ea98b323f12a58d007b980a48094e4e6c65))
* beta log to build 3 (14.48.0-beta.3) after PR 1861 ([c0fa2fb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c0fa2fb8e877d989441b2f09fd028ce0d4e5876f))
* beta log to build 3 (14.48.0-beta.3) after PR 1861 ([be3829e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/be3829e6a73ffd48728857e86ee238a464011845))
* **list:** explain task type status shapes ([8a5e5c5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8a5e5c52b7559c8d22839b9bd86b87191f2358ed))
* **list:** explain task type status shapes ([2c5992f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2c5992f4cc41d8b11e873bda8bcb66d2bf25fdd7))
* **tasks:** plan the high-severity dependency fixes as task 123 ([786fd7d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/786fd7d14fc98d1601c4e255d89b85583b85d68d))

## [14.47.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.47.0...v14.47.1) (2026-12-05)


### 🐛 Bug Fixes

* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([e6bb3ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e6bb3ac8b5a0e4569962b2f10a5659179064c4c0))
* **deps:** clear cross-spawn and websocket-driver critical CVEs from the image ([2e45973](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2e459733893d11dd3c2f2efd2d9b08feca37688e))

## [14.47.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.46.3...v14.47.0) (2026-12-05)


### 🚀 Features

* ask in-chat approvals and thread sidebar, connector page and permissions ([a794381](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a794381e643f1988e26f3ee3326d500e18de0483))
* connector permissions and pages, ask in-chat approvals ([e2b8dc8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e2b8dc8bbba2d3d68184009f3b3fba149b484e56))
* **connectors:** four-level tool permission and live tool lists (task 115) ([939210e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/939210ee70a4b469bddf84a0f45123d72e46cf7a))
* **connectors:** role connect policy, connector page and ask which app (tasks 116-118) ([db255eb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db255eb9a41f2a3dca1a2a356c47d7fe98d9b19e))
* **instance:** combine update checker with installation fingerprint ([9403d76](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9403d761a3651cbdcb2d08b0c0cf4251e7bd339c))
* **instance:** installation fingerprint with update channel and upgrade page redesign ([0caae96](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0caae96ac68b8295398c4c8bb985b3c58d989698))
* **instance:** installation fingerprint with update channel and upgrade page redesign ([cbb4a51](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cbb4a510909735724e12b8d24d0bb106133a6187))
* **mcp:** optional admin approval, taint off by default, self-service agent permissions ([eeec3f8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eeec3f8a0058f1978161e5d30211dc0c47ffb1d4))
* **mcp:** optional admin approval, taint off by default, self-service agent permissions ([d7def20](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d7def20751f0dae971312332d608a3a8744d9b9d))
* **settings:** add Install app option to My settings ([67b29d2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/67b29d2794434afba8d3b8c286213d8ea5c67d25))
* **settings:** add Install app option to My settings ([f70c5c2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f70c5c285931855d5bb6bc9623230209264584a2))
* **settings:** show phone install steps for iOS and Firefox on Android ([ca31412](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ca314126ec7b67f75a4d7c557e67cdb5420598af))
* **tasks:** flag a task with a reason, Jira-style ([b22bd25](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b22bd257aa9275615391b183629ba668739d0281))
* **tasks:** flag a task with a reason, Jira-style ([6c713e9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6c713e92dfa057d357fa7c0c865eb9426257c77c)), closes [#1849](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1849)
* **telemetry:** add installation fingerprint and anonymous telemetry ([6a86d3f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a86d3f553ffa9f069d8c163a3b4f18d7566b28f))
* **telemetry:** add startup ping, registry README and lastSeen index ([0d219ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0d219ba3246f5ac1a172104f06818f604062ad2d))


### 🐛 Bug Fixes

* **auth:** keep the tracker sign-in through the login page ([ada534f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ada534fc3d1287234d949d4c67b4f05bad9be0e4))
* **auth:** keep the tracker sign-in through the login page ([ec6e32e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ec6e32ebf94292ac3add1b7f47bb3a8bdcfcc99d))
* **connectors:** name custom apps and tidy the workspace connections ([d4092f0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d4092f0bd031c4d2322d7b82a99f20a18945ee4a))
* **connectors:** retry failed revokes and end tokens left by races or switched-off providers ([d4d0f87](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d4d0f879ebd4d7ac12dd03b8423fd388585edaf3))
* **connectors:** retry failed revokes and end tokens left by races or switched-off providers ([630853f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/630853f5a45bd3d5afb8144cf5be2ec9fb42f18d))
* **connectors:** skip the connect policy call when connectors are off ([a20c141](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a20c1411b3b992086bcbb3a0d6a8c645be43935f))
* keep admin grants with the owner and pass ci lint and specs ([2181c55](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2181c556e08b7f68fc465c77bb23d2c6037cb48a))
* **list:** keep the tags column visible when project data refreshes ([600b7c0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/600b7c0370183114f0e9adb9b4a90f1fce855f47))
* **list:** keep the tags column visible when project data refreshes ([#1854](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1854)) ([cd00b7c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cd00b7c1eaf4cbd5668854ecf05f519f1960e4ed))
* **mcp:** grant requested scopes in open consent; align tests with opt-in approval ([6340965](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6340965df798d85b07c5459d10792e16e3aad047))
* **projects:** redesign the New list dialog ([2f45275](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2f4527561ecc02e16190343259896c71bf6747ef))
* **projects:** redesign the New list dialog ([a380164](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a380164a7e0981932641550fd0f04e56cbcd08f5))
* **shell:** let Projects and other pages scroll after Home is opened ([3da29a9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3da29a9e3d1c84bc79923c23f9801120180b9cfa))
* **shell:** let Projects and other pages scroll after Home is opened ([9ab31a5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9ab31a53f4ae39462b8a713e0237c84e3466a52b))
* **tasks:** keep the estimate reason dialog's text box inside the dialog ([28e8113](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/28e81130b2bd9fb8f997004a878ead72b69d9eb3))
* **tasks:** keep the estimate reason dialog's text box inside the dialog ([86ea8da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/86ea8dac170708a372c71d3f50cba0c042f5af5e))
* **tasks:** size the flag banner and dialog text from tokens ([656e25b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/656e25b7372ab9216b3b047f648ea690ce4f97e6))
* **tests:** mock updateChecker in upgrade tests and register new routes ([208e1e6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/208e1e6a880cf739fc0e7e9394d0f2f9e65250c0))
* word the new connector audit keys and accept the optional ask thread route ([8c0a016](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8c0a0162dc97f93442cfcb88d53d231aebb98220))


### ⚡ Performance

* **connectors:** save a tool group in one write and log a lost chat grant ([7402f55](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7402f550550c476d88143001ede30a0943af12a5))


### 📘 Documentation

* **api:** describe the url the tracker handshake answers with ([ba75afc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ba75afc215056e427e168cc183b214b00583addd))
* beta log to build 13 and API docs before the v14.47.0 release ([ac55c28](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ac55c289c0e4079a68d9cf59bff2c14afec61082))
* beta log to build 13 and API docs before the v14.47.0 release ([7578c53](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7578c53efda1e0812f2d92ea248f60083605f82e))
* say what the ah_ws cookie holds, how long and how it goes ([69eb13c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/69eb13c44b590628ccdb906c99bcd8f5927bf05a))
* **settings:** document the Install app option and add task 109 ([d1321d1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d1321d178c1615c9d1eaf6bcb43002890d1f9b51))
* **tasks:** correct 091 progress against code, tests and the live feeds ([fe7ef0c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fe7ef0c6a9aaeb6df121b8fca548fc3905ce11a5))
* tick progress for installation fingerprint ([f9fa6f9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f9fa6f9a8d5ca89f7577bd416b91f8591a1d6a81))

## [14.46.3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.46.2...v14.46.3) (2026-11-17)


### 📘 Documentation

* beta log to build 3 since v14.46.2 ([7d3beff](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7d3beff9061dfac0d84c2ac09d3a20f1f50df7cb))
* beta log to build 3 since v14.46.2 ([f6c5b4e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f6c5b4e66a3ed028c0433888c19457972fa3cdea))

## [14.46.2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.46.1...v14.46.2) (2026-11-17)


### 🐛 Bug Fixes

* **auth:** leave the sign-in page before reloading after a sign-in link ([92f62dd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92f62dd4654a7c8480547f5d82622eb0a5997bf8))
* **auth:** leave the sign-in page before reloading after a sign-in link ([32f1887](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/32f18877befbeea708574c95049de70006843ae0))
* **auth:** leave the sign-in page first only after a sign-in link ([256471d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/256471d1e4c3af98d2ea37f6c12aece3a30b2314))
* **auth:** leave the sign-in page first only after a sign-in link ([2747b31](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2747b316e9db2ae416e153452e5da248aee8ea0c))
* **auth:** reload off the sign-in page even when the router refuses ([0c4e47c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0c4e47c115bb6cde0233e6ce23a929a2cbab2d12))

## [14.46.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.46.0...v14.46.1) (2026-11-17)


### 🐛 Bug Fixes

* **auth:** clickable workspace choice after a sign-in link; a way in for hosted owners ([9e0f3b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9e0f3b562a4dc1d9f8b115860072fc1202daf929))
* **auth:** clickable workspace choice after a sign-in link; a way in for hosted owners ([e688855](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e68885520ef1c859fab4397dc674eaf536a02570))

## [14.46.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.45.1...v14.46.0) (2026-11-17)


### 🚀 Features

* **workspaces:** create a workspace from inside the app ([62fcb90](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/62fcb90252a555e0b63877169fd529b274b2620c))
* **workspaces:** create a workspace from inside the app ([6d98674](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6d98674ea4db29382a721d9f97fa57ae02b4651b))


### 📘 Documentation

* **ci:** name the AlianHub VPS as the tracker downloads server ([24a9362](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/24a9362f6ea0a3d195565850827b775601bf158e))

## [14.45.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.45.0...v14.45.1) (2026-11-16)


### 🐛 Bug Fixes

* **deps:** install @modelcontextprotocol/sdk in the production image ([8f4ac5f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8f4ac5f98fa47bb34fff1a61ff579e5e8a60eb77))
* **deps:** install @modelcontextprotocol/sdk in the production image ([19820e2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/19820e2fcae86dd0c896929626fc09f998a78e61))

## [14.45.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.44.1...v14.45.0) (2026-11-14)


### 🚀 Features

* **demo:** real time logs, richer dashboards, and an executive overview ([59c8c5c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/59c8c5cc12cbd50ec7fcc0f54316bdde9e11eebb))


### 🐛 Bug Fixes

* **storage:** keep the uploader's id first in a Wasabi profile image name ([c91c4d6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c91c4d6c3d6384d5bbf8596642e2395bff986d81))

## [14.44.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.44.0...v14.44.1) (2026-11-14)


### 🐛 Bug Fixes

* **ci:** trigger Docker build after release-please auto-publishes a release ([bd10143](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bd10143076422fa924435ad90d6edb5b0cc65bc0))
* **ci:** trigger Docker build after release-please auto-publishes a release ([6a06ad9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a06ad9e94064216970befa4b486fab650732aec))
* **ci:** unset empty CSC_LINK/CSC_KEY_PASSWORD before packaging the tracker ([6aec001](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6aec00155b0aa5a937822f664d7da39f6de7b9d5))
* **deps:** bump mongoose to 8.24.9 for CVE-2026-125120 ([6d4daf9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6d4daf9a0f5f5e64f70154c1c5c7bdbb6933d0b4))
* **deps:** bump mongoose to 8.24.9 for CVE-2026-125120 ([97608c4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/97608c4f2de1bd260fcaec094469ae2ec28148bc))


### 📘 Documentation

* **tasks:** record the tracker CI fix and beta.2 release for task 091 ([93e080d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/93e080d1daf852340c571115b3f54d6e84e2120a))
* **tasks:** record the tracker CI fix and beta.2 release for task 091 ([4320456](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4320456b599c6bf0c31f44eeb0e61cc02c442b80))

## [14.44.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.43.0...v14.44.0) (2026-11-14)


### 🚀 Features

* **agents:** agents use only the connectors ticked on them ([7ba310a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7ba310a0aafc3bd6e44d77b6f07561843e6c7397))
* **ai:** connectors in the AI chat ([3395c59](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3395c5932f6a2891207c5856383b9be69ac8c9ca))
* **ai:** guide people through handing tasks to their own Claude Code ([e0721bc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e0721bc8541f0203d97689f9fb67077e217b1882))
* **ai:** guide people through handing tasks to their own Claude Code ([4e897f3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4e897f339d298db899c0458fea0f42771776bdd5))
* **ai:** redesign the Team packs page ([db00946](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db0094644d025d659bc3b328d2478ec7f21733f0))
* **ai:** redesign the Team packs page ([184d2fb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/184d2fb38d615ef66e45b1db76a3988f3e5da9af))
* **chat:** alert people to new messages and show an unread count on Chat ([c2c6f05](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c2c6f056edf46e3be96f2e47df282529f74e6708))
* **chat:** alert people to new messages and show an unread count on Chat ([a8530b4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a8530b4bb2154a14ee3db9d857dee98aba1cc7e7))
* **connectors:** build the Outlook connector on Microsoft Graph ([bac8791](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bac87914b83e49eaceae6b9654fd6bac2a14224e))
* **connectors:** connectors v2 with app MCP servers, Ask, agent ticks and one Connectors screen ([914bab1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/914bab1002047d12a5f93d4311da21b451f4963d))
* **connectors:** custom MCP servers added by address, every tool reviewed ([9ed5d93](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9ed5d937515f83bd4f15fc9132b67adbab98e3eb))
* **connectors:** hosted instances sign in through one shared address ([2265374](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2265374be61ecec296935e6b1aae06e093a028cd))
* **connectors:** one Connectors screen under AI › Customize ([d05b5b8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d05b5b8a048432aa711481c38d3165771a8bad91))
* **connectors:** owners and admins look again at a tool an app changed ([48fd937](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/48fd937cf494f13833a8527314639a44498e6502))
* **connectors:** per-user connectors with app MCP servers, Ask, agent ticks and one Connectors screen ([f5cbb05](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f5cbb052c139329be13bff6c3b305be0f41aafcb))
* **connectors:** reach apps through their own MCP servers ([02cd81e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/02cd81e8f35cd2c33d046bfe604dc262abe020ca))
* **connectors:** reach Notion, GitHub and six more apps through their MCP servers ([6d4e2ea](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6d4e2eace0e7425b9c241326b11021a0d53c779a))
* **connectors:** show each app's official logo on the Connectors screen ([20cb41c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20cb41c68d01a6729303cdb41b9e99e51158346f))
* **connectors:** sign in to apps that register themselves, or with a personal token ([643a77c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/643a77c5d77e0c2f30aa873bed8b4a2d3ac84dcf))
* **integrations:** move the GitHub sync into Integrations, apart from Connectors (task 106) ([3b3d422](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3b3d42251da883492e470c098c0c6a02e8b69983))
* **reports:** pick a whole team in the People filter ([bbc7a78](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bbc7a78ebb830848fc81e7a9c1d76d2f8920a041))
* **reports:** pick a whole team in the People filter ([8171b06](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8171b0680d5ef715f9efa4c5e454a2d4e7025e76))
* **tracker:** desktop tracker access by role, with seats only on plans that limit them ([c954e81](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c954e811fec23b000f6cde369da425ac6be923ff))
* **tracker:** desktop tracker access by role, with seats only on plans that limit them ([8f069c7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8f069c723b8fcb0f73055cf278300c76a9b5fd0d))
* **tracker:** redesign Settings &gt; Time tracking as plain cards ([92d7749](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92d77496755384b494bf35cdd1f4e6cf6e0b0e27))
* **tracker:** redesign Settings &gt; Time tracking as plain cards ([bfd354a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bfd354a7ae0336061a2dfd14ab059439e3b05ac1))
* **workload:** cells show the hours, tasks move from the side panel ([e449805](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e44980522ba73f94aa3653282506c02ce3ba001d))
* **workload:** cells show the hours, tasks move from the side panel ([9c181b1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9c181b18b7fbf0e5e4a8704f650da7c5ffe662f4))


### 🐛 Bug Fixes

* **ai:** scope the project search width so it does not depend on stylesheet order ([f40edd3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f40edd34bf4c603b540314da141087500526e19d))
* **connectors:** ask for connectors only where the server switched one on ([256882d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/256882db2b81d4abec72582eb82c74270be97bc0))
* **connectors:** point people to Connectors, not the old My connections page ([9136432](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/913643242dda8b8c888cb11b76b7f9dd31f070c8))
* **connectors:** register only the MCP tools that were reviewed ([e01086f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e01086f77a45f1b07585669c9fea2d89d959294a))
* **integrations:** open the section the address names on an open page (task 106) ([7c47809](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7c478093050193bd608e7441a87cc087b1602f92))
* **sso:** keep the return path and finish every SSO landing ([3874747](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3874747d9da0e60cec2bf270be884e816673b253))
* **sso:** land OIDC and SAML sign-ins in the workspace ([64b315e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/64b315ec2d14c5d73c365841eaa85f2e36b8582b))
* **sso:** land SSO sign-ins in the workspace and keep the return path ([156ae4c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/156ae4c1f54de49bd89f20d124a49b65356d9142))
* **sso:** stop a remembered account booting under the SSO landing ([09c4c0e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/09c4c0efd8cf66c25021778f4a0158369daa6c78))
* **sso:** stop a remembered account booting under the SSO landing ([d51dac8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d51dac8d7fc29af1c78fc98a1b981a8534e09371))
* **ui:** size the Team packs project search with two classes ([18cc91d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/18cc91dd32b8a259beccf72cc0243698d10949fb))
* **workload:** draw the panel's drag grip in --ink-2 ([d609a3a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d609a3a5cd9a3cecfbbd7b5fde48d1d359ce2dab))


### ♻️ Refactors

* **connectors:** remove the old google calendar and cloud storage paths ([d850ef7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d850ef760a2735294d52a46e0849755e25399bdc))
* **connectors:** remove the old slack bot paths ([22a20df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/22a20df16181935efaaf6bb77ffc815a8c7d1e8c))


### 📘 Documentation

* add SEO, AEO and GEO metadata, robots.txt and llms.txt to the docs site (task 105) ([61e1afe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/61e1afe880c2d782eccb6d710fb88a8dc8651a20))
* add SEO, AEO and GEO metadata, robots.txt and llms.txt to the docs site (task 105) ([abcad05](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/abcad059e3ea9615b69eee6648e18bc7643c52bf))
* beta log to build 17, api doc, task progress for 092, 093, 102-105 ([89f9e5e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/89f9e5ec77e6ea1064a461731dcfd91bfa11e37a))
* beta log to build 17, api doc, task progress for 092, 093, 102-105 ([90b56f8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/90b56f8df8eeef6fcdc850ce7fcd36543ba7b771))
* **connectors:** document connectors and the integrations split on the docs site ([4a2dd57](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4a2dd57693499b804a0014de7489d7e3eae3ca32))
* **connectors:** document connectors and the integrations split on the docs site ([ea72766](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ea727660a1c27e5f6b8859e21ee8e8e4955b06aa))
* **tasks:** 097, 098 and 099 are active ([eef5783](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eef5783ed69edc4edb64bbbabf1a0d913249ac41))
* **tasks:** connector plan v2 on the built module ([45c64e0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/45c64e0b13476735b04d3747400148a41d0a2f23))
* **tasks:** connector v2 tasks built on the transport branch ([e633948](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e633948f2943a8cfb895d0501934c0c87db0a802))
* **tasks:** official connector logos replace the initials (101) ([1097db6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1097db61fb32010693bbedaa9d1883140188e001))
* **tasks:** tell connectors and integrations apart (056 v2.1, task 106) ([b943517](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b94351797355241a9cc1988c268f03b7810ab1ed))

## [14.43.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.42.0...v14.43.0) (2026-11-06)


### 🚀 Features

* **analytics:** optional Google Analytics from GA_MEASUREMENT_ID ([d66ca33](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d66ca3349c934aeb5b91ac1e286996a2575b9835))
* **analytics:** optional Google Analytics from GA_MEASUREMENT_ID ([95b98db](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/95b98db66df006005ee56af3cf210de31815c078))
* **auth:** workspace hint cookie and tracker sign-in round trip ([addd39f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/addd39fc8c5156ee727b3ad5073c5ede044cff11))
* **tracker:** sign in without typing the workspace ([d78e7d5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d78e7d52695babedc4d8892fb932532012b89bcc))
* **tracker:** sign in without typing the workspace ([25c385c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/25c385c259fa4476b4986ef73f2a661d19afb477))


### 🐛 Bug Fixes

* **analytics:** send the route pattern, never workspace or project ids ([5b44e6d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5b44e6d0cebdaf2ab5f38ea6a7d9f0269fc949f1))
* **ask:** ask for the skill list only with the right to see it ([1f40087](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1f400879172ef2e9863d638397eee44f3caec68a))
* **auth:** the control plane sets WORKSPACE_HINT_DOMAIN when it creates an instance ([c402d85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c402d85df6b44f73cd7cb195b49b419fa9ebb428))
* keep ids out of Google Analytics and keep a workspace's path for the tracker ([3033259](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/30332599de97c866295a81d209d9045481a60aec))
* link the remaining help.alianhub.com references to docs.alianhub.com ([87ae741](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/87ae74142a8d9c2023669befc7f6c748d4ec4a15))
* link the remaining help.alianhub.com references to docs.alianhub.com ([0459018](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/04590186b34bb879057b2d65d03b4ea586e130ef))
* point documentation links at docs.alianhub.com ([b9c6134](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b9c61343a71fac1969cd4e635187d644bb95a511))
* **settings:** default new users to System theme and Full menu ([cecfcfc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cecfcfceeafa4accb5abe245cb44ad28798086f9))
* **settings:** default new users to System theme and Full menu ([d9e70d4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d9e70d46c7313ee487460765ac2977595b3c635f))
* **tracker:** name a workspace served under a path with that path ([26716b3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/26716b3ea5c088ec4d18ab583c61f18f93582143))
* **tracker:** show the sign-in screen when a workspace refuses the code ([5a474f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5a474f74a774b64301703aef4444898cc9ef324d))
* **tracker:** start the main process and deliver every connect link ([cd705ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cd705baf548c3c7ef00e1e1ca00d0d2871891395))


### 📘 Documentation

* beta log from v14.42.0, to build 7 ([94f7843](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/94f7843ea469b014f3544c821becdb7e54206d4e))
* beta log to build 21, api doc, task 091 progress ([73b45a5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/73b45a55bd06dd216ab7a13fb32933b33e887cc1))
* beta log to build 7 (since v14.42.0), api doc, task 091 progress ([3ebd63d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3ebd63d2e56f15897a4860eb0c9c1434017e9140))
* beta log to build 9, task 091 progress ([e78b41e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e78b41e717b35a7c19ae66b2b08c27b4bbfec8b2))
* beta log to build 9, task 091 progress ([d79b6f2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d79b6f244014acb2c3b6979ac21d0c97643364f0))
* **tasks:** 090 finder hosted locally, end-to-end through it ([2de03bf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2de03bfa0b019879ab3aa79510068a06c3064dd6))
* **tasks:** 090 tracker sign-in finds the workspace ([c2af5ea](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c2af5eaa530ea7d3935753ce66d8b62ffc205e67))
* **tasks:** renumber the tracker finder task to 091 ([823748a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/823748ac279aa3b2a160af4ccf446dc86939813a))

## [14.42.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.41.0...v14.42.0) (2026-11-03)


### 🚀 Features

* **ai:** agents and skills by role, with owner/admin approval ([49dff9e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/49dff9ef965785451a9a488e5738a6fed013ce9b))
* **ai:** ai access by role, with owner/admin approval for agents and skills ([4a3041f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4a3041f379d5c2913f7f8ea2727684253a906e3a))
* **ai:** per-role ai rights in security & permissions ([289de4c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/289de4cb73d07ac5bc0259d442833ae49dcda47b))
* **ai:** split the agent settings page into tabs ([8db7b59](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8db7b59140121e4e52dc48c085ef807923c9d843))
* **ai:** split the agent settings page into tabs ([03358b1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/03358b154acdb52131e9827c17de79de69f2051b))
* **ai:** web screens for ai rights, agent approval and sharing ([10e11cd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/10e11cd51a1b094de6ff253ba15e034bf5664d75))
* **ask:** project briefings and a grouped @ picker for projects, lists, tasks, docs and people ([1050d8a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1050d8a0c795b229e334731304bf9fe062bd31cd))
* **ask:** project briefings and a grouped @ picker for projects, lists, tasks, docs and people ([0415388](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/04153881524420b3ed5a1f083ba51c94df87791b))
* **billing:** close the in-app billing on a hosted instance ([92f2a8c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92f2a8cd2871820567611c3360ce833e8b68fff6))
* **deploy:** managed tenant stack template and one-command bring-up ([4bc24d7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4bc24d70aec9bb02059f80517d8d66c9e0af0260))
* **deploy:** route a managed instance's custom domain (cloud task 085) ([ca7f834](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ca7f834120acd3031fc66e02de791b9340787af8))
* **deploy:** route a managed instance's custom domain (cloud task 085) ([ef997d6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ef997d61573e532eec5844fe0e4a23ee91293f1f))
* **docker:** name containers, volumes and network after the compose project ([4aae260](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4aae2603a92fd555cbdf3ee3fae8f723cdf88648))
* **entitlements:** add the Plan & usage page, plan banner and suspended notice ([ae843d6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ae843d6fc11afd766f728754b2024e37821a9b4e))
* **entitlements:** enforce the plan on the server ([0791d6d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0791d6de768c650dd818d2bc3a002de5c252c61c))
* **instance:** add HOSTING_MODE and a platform settings source ([aa7abda](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/aa7abda286d1f01a5fc6f5838b859ee1a0a17883))
* **instance:** classify every setting and env variable for hosting ([269c053](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/269c05396973728e92764a6b4972c4e4986fc337))
* **instance:** close operator routes to a hosted owner and add restart ([4cef01e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4cef01e9502755104a8fcecf0e4be31b3e794fa8))
* **instance:** settings an owner can fill in, grouped with setup steps ([c5a1f1e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c5a1f1e66f0c527e53869fe324bbcb871cf3265b))
* **instance:** settings an owner can fill in, grouped with setup steps ([016ddc2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/016ddc2f2c5d160368326dc19210095821d25592))
* **instance:** show a hosted owner what AlianHub Cloud runs ([b3948a3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b3948a3856ff63dd69ad45b27a6067915604a4bd))
* link previews with title, description and share image ([6a5e6a0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a5e6a08683d1570d85ba047e584b1dc22e60493))
* link previews with title, description and share image ([6558be7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6558be7743395ff5826f0069651a82d7264f5f7a))
* **mail:** send through Amazon SES or Resend, not only SMTP ([9474652](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9474652cdab16490313ee7fc2f6916f23f32b91f))
* **mail:** send through Amazon SES or Resend, not only SMTP ([73a0c8c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/73a0c8c5cb63721010f3e800ac3283a711b220ea))
* **managed:** add backup and restore scripts for tenant stacks ([21bf3fe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/21bf3fe7c5e2baaab7b52c8cc8a743695b7bcf1c))
* **managed:** add backup and restore scripts for tenant stacks ([7c37203](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7c3720323c799ec16d2932a73ea1490224002000))
* **platform:** owner activation, portal sign-in and hosted banners ([52cea39](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/52cea39fd41cb1eba09fd3f95aa5b9b34cad828a))
* **platform:** platform API on hosted instances ([9040949](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/904094925c2ae633a6c97b028b1c9876e4c29be7))
* **setup:** close the setup wizard on a hosted instance ([3d6b531](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d6b5312a9a906b3a685d4e5fc4bde0df9aa4c56))
* **shell:** link the source code of the running build ([05d1ccb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/05d1ccbdd3cf32b0ac6d9c2d0d5b157f229dbaba))
* **storage:** add storage:migrate --to-prefix ([69baf0e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/69baf0e70297f9cf6110dcd1f9eca7dda75fef64))
* **storage:** one layout, client factory and store for every S3 call ([8cae59c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8cae59c4a6fb53e3b9d6121bb707dedaa7e6d6de))
* **storage:** provider-neutral S3 settings with Wasabi fallbacks ([1e1a4b1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1e1a4b1137a0ac0816abdfa6bcc965868a8d6362))
* **storage:** reconcile usage nightly and empty a deleted workspace ([558e334](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/558e334a83f3c0fddb213aaa66d08f5823deb1e1))
* **timesheet:** move the project, tracker, approvals and variance reports onto the shared layout ([a14bd35](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a14bd350e004df2500ff010a8e93a908f3546023))
* **timesheet:** narrow report filter options by the chosen people with any or all ([3cc9bdf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3cc9bdf1ae4a0cebbba6d8dccb610571a204a93d))
* **timesheet:** one layout, deep filters and export on every Time report ([f81c08a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f81c08aaa57264adec4d9913c3f3275f637285cc))
* **timesheet:** shared report toolbar, filter bar and export for Mine and Workload ([03319b1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/03319b1703657d99ccc18266b7c064db534d2b81))
* **tracker:** answer the desktop tracker's handshake and describe its card ([7b7cbb0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7b7cbb09bfb2cc7dfa44ea5f815c7f19118661f6))
* **tracker:** connect the desktop tracker to any workspace ([cc42907](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cc42907fbd142b43cab2c11cdf9b1ba25bf10020))
* **tracker:** show the desktop app card in Settings &gt; Time tracking ([a522e51](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a522e51e44d672d11709e0734e6dae4abe811a8b))


### 🐛 Bug Fixes

* **ai:** keep the ai row flags in the rules schema and give new guests a migrated guest's ai ([dabf3dc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dabf3dce5dc9cc818ae151426bc6ed69ede828b7))
* **ai:** size the project search box with two classes ([f214ee4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f214ee43c9fb1cba2538b074abff0eb1d580a9bc))
* **ask:** briefing fixes from the demo data check, picked name stays in the question ([ca2c819](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ca2c819d65017077912d11ec145bc9dd2095f2ec))
* **auth:** let the single-card auth shell fill the page width ([c3e1e56](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c3e1e56d12bfe15a154a11d9a6c1bf81ca909a02))
* **auth:** use a token for the setup chip hover border ([68499a7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/68499a739a482703c371ae5bd14e0ffec5ea35ac))
* **deps:** clear the critical CVEs the image scan reports ([179efa0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/179efa0d92e107ec669b746b58eb58cdcd5369cc))
* **deps:** clear the critical CVEs the image scan reports ([9f5d720](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9f5d720414d529f5cbf74009be4a6dcfc19d8884))
* **docs:** drop the control-character regex the backend lint rejects (task 088) ([ef667a4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ef667a4bc8f3761e616789bc0ede8e3eea9dac87))
* **empty-state:** keep the padded empty state inside its card ([6ef5286](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6ef528640de05b340452c61f2e545427b0395094))
* **entitlements:** list the workspace limit guard in front of the company create upload ([92e0486](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92e04868a3b7485582a7667ceac5a2d635acebcb))
* **inbox:** give workspace notices the uniqueId the notifications schema requires ([6a7da91](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a7da91a4d66e120c46909aae6c62e5c68bfd316))
* **instance:** give the restart audit row words and list its route ([155ca74](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/155ca74282517375f36a882975a89329b45073d0))
* **managed:** back up a stopped stack by starting its mongo alone ([8389bc1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8389bc156f4670ac0e9e3995cad1b9d0943a4c22))
* **platform:** keep the lastSeenAt write off the request path ([979ef1b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/979ef1b50fe59a6b2190bede3bac9aff10a20fb5))
* **platform:** keep the support account to its support session ([5b80b5b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5b80b5b280b88822ecd8979842928e3c3f22e1e2))
* **platform:** key the lockout on the trusted request address ([da14cc1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/da14cc1b5976c95d0f4b2d9f80ab89f98cc44132))
* **project:** line project detail values up with their labels ([a4bd22b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a4bd22b4fca880c18bd2e5a60f07fafcf152f1e3))
* serve the shell as middleware and unpin the ai-connection test clock ([3309d15](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3309d1594383b4b473ff6c388e943939dd1bf0b1))
* **shell:** centre rail labels that wrap onto two lines ([c8cf1f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c8cf1f7f4e12f46c452db9c619dca61d3dd4a8d4))
* **tags:** list view shows new tags and the tag picker reads in dark mode ([5f9b97d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5f9b97d22daf06f67f3adfe64b36618f026ee6e5))
* **tags:** list view shows new tags and the tag picker reads in dark mode ([73aa686](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/73aa686f444463bef8261d7cc0d42a9de4348df3))
* **task-detail:** apply the properties column row style again ([423f91e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/423f91ec199d0b910835629eef0ac76d425ea171))
* **team:** keep activity times on one line in 12-hour locales ([e77ca5d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e77ca5d8c1213c449e945cde10a27e710deec7cf))
* **timesheet:** pick a custom report range on the app's calendar instead of native date boxes ([dc4a60f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dc4a60fcdf47d2d0b0af826daec34ddb1d60e41b))
* **timesheet:** show each tracker screenshot's box and loading state from the first paint ([ba40d98](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ba40d98d0ab910dcdc4ac5d819893159e0b153de))
* **timesheet:** show each tracker screenshot's box and loading state from the first paint ([af9dd1a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/af9dd1a729f534729ace27d3568dd90dcf5e2159))
* **tracker:** return to sign-in when the session cannot be refreshed ([30a5d0e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/30a5d0e298633cef5a4f2f9b6e55014ec0ec4d90))
* **tracker:** return to sign-in when the session cannot be refreshed (ABFT-73) ([1f4e526](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1f4e52611eb5cd4204aaa5188cfef0550e227f93))
* **ui:** quick UI review — seven small layout and theme fixes (task 089) ([15d2558](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/15d2558a89ea182d08f4e4e0c6d5b3ed55af9adb))


### ⚡ Performance

* **timesheet:** index time logs by date and scope task filters to the range ([4041525](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4041525d6173f40e5d64fc1bf7089d23320226ec))
* **timesheet:** sum workload logged minutes per person and day in the database ([f9e78cb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f9e78cb4bbbe4e17a992027df2e32992824726ea))


### 📘 Documentation

* add the AlianHub documentation site (task 088) ([c70256a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c70256a6f23aad7e1334840a45fd117e04d59065))
* add the AlianHub documentation site, published to docs.alianhub.com (task 088) ([05ac0a0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/05ac0a03771dbd1b6c5c96c79199f27526a457b0))
* **api:** regenerate the API reference after the cloud merges ([b28168b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b28168bfe93ec2690920332c0870ce9bf62a38e1))
* beta log to build 9 and record the merge of task 058 ([3fae80f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3fae80f78904de5a4f81cd6e79e81216367ae7ba))
* beta log to build 9 and record the merge of task 058 ([c57c837](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c57c837ec7a139dd635240df32c1654bcb8a93c6))
* **platform:** document the platform API of hosted instances ([3328368](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/33283688e4e8bb52e85baa4306b11e7c4cb325d5))
* show a Try the live demo button in the docs header (task 088) ([67f2aa4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/67f2aa4ca0fcd1b039c40cc6c9347120cf50fb71))
* **tasks:** 082 progress, both PRs open ([94236c7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/94236c738df2dadcfabc97b4f698b28d3022a8ff))
* **tasks:** 083 blocked on the quarantined SES user ([959603a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/959603a1e49844a676e11ef543634bc9276a6311))
* **tasks:** 083 real SES sends worked ([fa6706b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fa6706b0dbd7aa11f842ce4cf93ab9a1f355b584))
* **tasks:** 087 moved onto staging ([aafdb9f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/aafdb9f9ea8bb5b12e8ad68a38ad5a2d41d0648e))
* **tasks:** add 074 and plan m2 on route 53 and wasabi ([b94b25e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b94b25ef97507ab625e3882d70dc386942521d7d))
* **tasks:** add 074 local docker host and record its build ([e22827d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e22827d46f34c3c944a5cac85be7abf52ee080a4))
* **tasks:** add task 080, cloud plans choose their server ([4190738](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/41907388048ec7e3bf1de3e150e798f9155b6014))
* **tasks:** add task 080, the cloud catalog editor, as done ([36b9df7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/36b9df745965983df4606d98789322fb2e7675ad))
* **tasks:** add task 080, the cloud catalog editor, as done ([9a2c446](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9a2c4464e9e4b2f6d887b08b11e3a58b6207f069))
* **tasks:** add task 081, cloud plans choose their server ([d10b094](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d10b094a72c900673688fa2e54e94d00e873b2a6))
* **tasks:** add task 082, Amazon SES mail everywhere ([5f1d62c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5f1d62ce362f39068ae4382b2b5f5427d88581b5))
* **tasks:** add task 082, cloud orchestrator hardening ([d292e00](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d292e0070a4713d34912a113a9bd8f60a5a819e0))
* **tasks:** add task 082, cloud orchestrator hardening ([8d18fd8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8d18fd802345b4806029870ef686c3418354a635))
* **tasks:** add task 089 quick UI review ([46044df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/46044dfa7f1d04b1a53efc769a8cfc62d7a4cf94))
* **tasks:** add the task 089 review report ([2beee90](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2beee9080e66a36e2052b2a5775e29f501f96944))
* **tasks:** keep dns on quic.cloud and record the wasabi names ([104ad67](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/104ad6770096159cd478593e33253533b52515d8))
* **tasks:** log the local review of task 059 against the demo database ([db15068](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db15068a33d10849e170a74000d96480ec673e94))
* **tasks:** plan AlianHub Cloud (060-073) and start M1 ([e6ac229](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e6ac2292e40c6448ae86210e3ce3ff4fa2155240))
* **tasks:** plan m2 on route 53 and wasabi and record its overnight build ([bdfa3c1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bdfa3c124688cea47b4b55b19b58bb05e99884bd))
* **tasks:** record 061 progress and decisions ([c6b8100](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c6b81002419fd5f2a23775b083a320f4ab8e482d))
* **tasks:** record 062 progress and decisions ([a435914](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a435914da63a1fd9d6fad8c5abe74409cdd59c84))
* **tasks:** record 063 progress and decisions ([33f309d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/33f309df5cff7714e005c2701610828912f6dd19))
* **tasks:** record 064 progress and decisions ([3d42609](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d42609e74e202b75e948eb2be60f2a2c7afcecb))
* **tasks:** record 065 progress, decisions and what is left to run ([f4cc12d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f4cc12dfc6417e03ef5ea384853d2d134389dc3f))
* **tasks:** record 066 progress and the tracker release checklist ([5c00b3b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5c00b3ba5e3c93d3c468d7c52b656ce446ec3013))
* **tasks:** record 086 test results and follow-ups ([47e401d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/47e401d9c003c26338bfb31661e297752d3da049))
* **tasks:** record M1 and M3 progress; start 067 and 072 ([7a8c60a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7a8c60a1d04e6672c89fe62d14f38b8f71de5637))
* **tasks:** record the 062 lastSeenAt fix ([f16d477](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f16d477181377b80bd8132bf47bf9a2e618ce891))
* **tasks:** record the alianhub-cloud repository on github ([56ff83e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/56ff83edba6f9e262466751d99d0482962e6f66f))
* **tasks:** record the staging merge and test results for task 060 ([5c0160d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5c0160db3c6cf1442ab4ae943b5ff2442eec7f44))
* **tasks:** renumber cloud plan servers to task 081 ([a35912e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a35912eb2ff5bbec8aa5dd7cb04b794134ce8290))
* **tasks:** split task 056 into sub tasks 061-077 ([e5e0fb0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e5e0fb0f78f55251ea085540ae582dc2e02e42f8))
* **tasks:** split task 056 into sub tasks 061-077 ([76e4660](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/76e466096169e52c0a9f6b9405bdba9c3d9c626c))
* **tasks:** split task 056 into two independent tracks, beta log to build 14 ([09b7538](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/09b7538e3fa30ffcc89785c7a4970dc6c159c32a))
* **tasks:** split task 056 into two independent tracks, beta log to build 14 ([3f2d247](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3f2d2472e289f1545698c974f2faf8f32637362d))

## [14.41.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.40.2...v14.41.0) (2026-10-26)


### 🚀 Features

* **projects:** open, archived and closed tabs; restore returns the exact previous state ([d7ecdc5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d7ecdc5f2fa893cc6373a84706eada096a591e3f))
* **projects:** open, archived and closed tabs; restore returns the exact previous state ([d49a6fa](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d49a6fa33fa94427b84f8fb541d8ee891b374dad))
* **projects:** search the project tree sidebar ([f244b04](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f244b04c237fdccc48d6b93665df1c9769d96438))
* **projects:** search the projects list by name or code ([fd97db3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fd97db3d7e410e0a375477b95d4efbde2f25fb33))
* **projects:** search the projects list by name or code ([845cfd5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/845cfd5f2d94b9d3a712282b6baa3540280bb6d3))
* **scripts:** record the product demo and how-to videos ([7b69651](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7b69651c9df7b23ab1c2b1bedcbf209cc06165e8))


### 🐛 Bug Fixes

* env update ([155e160](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/155e16055a37eb22b3e1df9a54aa88807432cbd5))
* **projects:** the header buttons, task panel controls and menus share one style ([a55512e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a55512e7592e6770c2a6cc590728ee06094beb55))
* **projects:** the header buttons, task panel controls and menus share one style ([354635c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/354635cfa90625926ccab4f210dc07f7ccf639ff))


### 📘 Documentation

* **tasks:** add task 056, PRD for personal app connectors ([5af2467](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5af246723094ac93047f4b0ed4111b97f6c5920c))
* **tasks:** add task 056, PRD for personal app connectors ([fa1f4a5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fa1f4a514ad0b0054566406af31a57c0b767d232))
* **tasks:** answer the open questions in the task 056 PRD ([10c7721](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/10c77219cd5d3a8dce590ab03c7a0f232431a3c6))

## [14.40.2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.40.1...v14.40.2) (2026-10-20)


### 🐛 Bug Fixes

* **projects:** the new-project pickers open above the modal ([a45023a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a45023a66399c8cc8e070aa5f681ad1070ce93f0))
* **projects:** the new-project pickers open above the modal ([a2184f3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a2184f38c09b7415d83d4ad29a2a1e76d58c8395))

## [14.40.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.40.0...v14.40.1) (2026-10-20)


### 🐛 Bug Fixes

* allow a separate SMTP login user (NODEMAILER_USER) ([d5b6240](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d5b6240204c1355ae11ea55a8f48fae5ddfd633d))
* **shell:** fit the app shell under the demo banner ([079e770](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/079e7706d21b68fd3ea6bfeadc2a46f708f64afc))

## [14.40.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.39.0...v14.40.0) (2026-10-19)


### 🚀 Features

* **auth:** fill in the demo account and add a one-click "Try the demo" button ([7b6a5ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7b6a5bad00fb16c1a07fbd8b3ed247471f289802))
* **demo:** an industry demo for every company blueprint, named by industry ([55beb79](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/55beb7999e0e8881dc4fcb963d4089cb4f2ca9bd))
* **demo:** dispatcher, Company view and workflow runs in the industry demos ([29bfc0d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/29bfc0dab66403b9ca245b977c8604e0b14c9d3d))
* **demo:** industry demo companies with role agents, automations, routing and workflows ([149fb19](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/149fb192d94df5d99d92d6f0209ca0d613bf342f))


### 🐛 Bug Fixes

* **automations:** book a delayed job on the inline queue instead of awaiting it ([0752af1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0752af11347664cae4fc21a0fbae27b4a2526b90))
* **oauth:** accept clients that name grant types the server does not run ([d0e9eee](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d0e9eee20561f7a17282f4f5dbe8fd104b27f59c))
* **permissions:** gate project-wise permission UI by plan feature ([bbd92ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bbd92baf155c17616570a9017c8302d58f40bddb))
* **workflows:** name who a waiting run waits for instead of a user id ([c8e861c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c8e861c51a58ebbf17c5e5c650c7bfae9e524c2e))


### 📘 Documentation

* beta log to build 2 and close task 051 (demo login) ([5de9215](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5de921512599084a1d6a7ff379583e9d5ee111e8))
* beta log to build 7 and close tasks 052 to 054 (industry demos) ([f3cd8f1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3cd8f1ac4ef8e78b4447c063e267f22fd08dcd2))
* beta log to build 8 and record the Claude connector fix in task 018 ([b189b15](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b189b15f722700243c0899042130fd6b20f84ea6))
* **demo:** drop the note that inline-queue approvals hang ([bbbc80f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bbbc80f40f7b3124b953e72c9205dfe8ea010eeb))

## [14.39.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.38.1...v14.39.0) (2026-10-14)


### 🚀 Features

* **inbox:** an approved change offers a link to the project it made or changed ([bec74b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bec74b5dcc52af9ff4da44cc2556a16a88457f21))


### 🐛 Bug Fixes

* **auth:** keep the new invitee's session across the reload; keep the undo button's own rule ([733ff0d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/733ff0d9b85f9e03de000671123b1be765c8e535))
* **auth:** set up a new invitee's notifications on the session that carries the workspace ([94a828c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/94a828ca5b5ce08412cb1582f35085d4dcf2687d))
* **auth:** the log-in page says how to get an account on an invitation-only server ([f931e1c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f931e1c315c764f79e1c21d8b97a85f98d6aef50))
* **auth:** the log-in page says how to get an account on an invitation-only server ([33f0618](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/33f06187bf412bf31ae383fc7603450f77e0ba50))
* defects from the 046 leftover hand check on staging ([af2d746](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/af2d7466808d1eda59527ef1b9f39ca5d31556ee))
* defects from the 046 leftover hand check on staging ([b278601](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b2786019aa4f0934cb73e16ddd840d2d320511ad))
* **frontend:** object and array props default to a value, not undefined ([e346161](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e3461612019e9c400f5a984720de9dbd50d3d52e))
* **frontend:** object and array props default to a value, not undefined ([0479256](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/04792561826e1cc3fbd5f6bac235b847f2075b7e))
* **frontend:** read optional fields of object props that now default to {} ([dff0292](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dff02929e456baead1b412063b183f09a9bdc5a4))
* **home:** what next points at the person's own work before the sample project ([c5a8242](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c5a82425590d93091186193b810587d9aec672a6))
* keep the muted My Work placeholder readable under its opacity cue ([1fd8f34](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fd8f3482feff0f19ff7f5e64269ca3c79ef9b29))
* **lists:** announce task-count changes and drop the empty starter list from an AI-planned project ([35d831f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/35d831f44883cb24cc68758458a15180c054d306))
* newcomer run 2 and hand-check findings ([fc13864](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc13864905f773962bf56219865bc18ec57aee50))
* **onboarding:** sign a new invitee in and keep the tour card off the first rows ([14f4863](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/14f4863b53237a30d1a1db98139e9db3f55bd11a))
* review of [#1681](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1681) — sign out on a failed join, scope the tile scrim, reset the Open link ([4c1e49a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4c1e49a742d0323f8148d12dd8b2e5ec9eaca4eb))
* **ui:** readable project letter tiles and an explained empty archive view ([31f27cb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/31f27cb02a08744799bd941b94871a534e69fcdf))


### 📘 Documentation

* **047:** newcomer run 2 from the install wizard on path A ([d2778a3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d2778a368b82c9382d1595ca4a164f2f0995d124))
* **047:** newcomer run 2 on the connect path ([c16a2d9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c16a2d9a29a0195ddc35e46dfc1c19ed005be7db))
* **047:** newcomer run 2 on the connect path ([b5dff5e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b5dff5ebd9427175386e2b6a57e8751d23bdad0c))
* **agents:** the guide lists all eight company blueprints ([1346aea](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1346aea04fa2691c3d0f5ec0f418e60be0e9aa81))
* **agents:** the guide lists all eight company blueprints ([4b43c5d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4b43c5d5acab0bfe10f2af7eefb8bc3ef0d2ffb9))

## [14.38.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.38.0...v14.38.1) (2026-10-14)


### 📘 Documentation

* **readme:** a product landing page layout ([13733b3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/13733b3a379433eb8a28dfae77c54882290714e8))
* **readme:** a product landing page layout ([7035ed9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7035ed9f43ab88705f6563087969b67790c92125))
* **readme:** lead with AI and add an AI section ([97d0f78](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/97d0f78ccc2e5c228adb98efeb063d9b8632a326))
* **readme:** one workspace for every team ([9701d94](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9701d9477dac9bee87738f551029fc897ec78818))
* **readme:** replace the old screenshots with the current app ([2cd4a26](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2cd4a26c5c7105b8e7ec23865562882c6bf5a7ca))
* **readme:** replace the old screenshots with the current app ([a8d233a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a8d233abbf10adae29401ebdd625fde4cda3d0a3))

## [14.38.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.37.0...v14.38.0) (2026-10-14)


### 🚀 Features

* **ai:** a plan can add a project dashboard ([d8163b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d8163b5710b8dc49928f66cb1de8cd007ca34fb0))


### 📘 Documentation

* **readme:** add light and dark screenshots, requirements, upgrade note and what's new ([#1657](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1657)) ([0895fc3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0895fc39ddcd158ffdd270c4fa3df47e998251d1))
* **readme:** add navigation, a feature grid, an AI flow diagram and collapsible FAQ ([#1655](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1655)) ([b4dbdb7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b4dbdb7b0e6b3bba0059d54dc2ff66a46735f467))

## [14.37.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.36.0...v14.37.0) (2026-10-13)


### 🚀 Features

* **agents:** a company blueprint picker ([b01c903](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b01c903fb1b98427d81b8cbf17393b3a24a7c5ba))
* **agents:** a role's who-it-is line reads the workspace's tuned playbook ([b02bc51](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b02bc51204c1c3ecb49274d007ffd481ae12ef02))
* **agents:** a Team filter in the catalogue shows each team's roles ([4a5b059](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4a5b059474659021ab5094bac73a0cffcdb28de3))
* **agents:** a team pack brings its starter rules and proposes its tags ([baa5a69](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/baa5a69e4f97df886a9e49885791bae901de37ab))
* **agents:** a team pack creates one agent per role ([dbddffc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dbddffc54fa7c03cdbc0ffb054da4f6efb93a911))
* **agents:** a workspace may tune a role playbook ([6c2e10a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6c2e10a0c0e0c8bf0feed0c78ea7d8967d7cf954))
* **agents:** an agent can play a role, and the dispatcher keeps to its projects ([1e65e2b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1e65e2ba611fa542866b4b0bf5d81440b75dcd95))
* **agents:** edit dispatcher roles, rules and needs routing on the project ([2bb9aed](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2bb9aed608b312783b01aa59ba1822401be2d057))
* **agents:** every role playbook names its team ([7352eca](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7352eca3af601bfe84d87daec48342d66f7ad2ba))
* **agents:** one route turns a team pack's roles on in projects, undoable ([4d7bd17](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4d7bd173f3874b73ec45c869614c1b40751d5c62))
* **agents:** relay dispatcher changes to the company's open pages ([0f96ea6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0f96ea638766ef115d5f270d6bc3ee11a9499719))
* **agents:** role hand-overs as workflow steps and the ready-made team workflows ([98be301](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/98be30181704efdd4c9af1373486295327d5df97))
* **agents:** role hand-overs as workflow steps and the ready-made team workflows ([dca4949](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dca4949aba4d2f498f19e19d92734b6c49e586b1))
* **agents:** role playbooks as prompts and skills for the connected ai ([bc5abcf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bc5abcfdb64ce99ebe394d66211eb3a3ae30e2c8))
* **agents:** show the dispatcher's role on a task and its mode on the project ([1dc3745](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1dc374540929dd06aa6ec77cd0238c5823b06e07))
* **agents:** store dispatcher settings and routing decisions ([b95d35c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b95d35cc045d2a02eaa4c38a65c06c02d2e004cd))
* **agents:** team packs page turns a pack on in chosen projects, with undo ([23569d3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/23569d3736c7e93f7045173c7173da4cbd57c70d))
* **agents:** team packs: a Team filter in the catalogue and one-click packs ([e28e2f1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e28e2f11fab8aa6892ba82daddb7600019651879))
* **agents:** the company view, an org chart and a flow board ([457cb0b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/457cb0bc3b8a06acd0eb89b9b90e3f953d5c5a34))
* **agents:** the dispatcher may guess a role with a model ([798f0ae](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/798f0ae1253f1e4f044d7a91366c17eedcdeb76a))
* **agents:** the dispatcher routes a task to a role in suggest or apply mode ([08f6904](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/08f6904523c31039bc6cd19151a42b96d54dc57d))
* **agents:** the model guess reads each role's who-it-is line per workspace ([2954068](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2954068ffb6b1f9c22b8f2883f4e88454a6abf82))
* **agents:** the project manager triages new tasks with the server model ([842f72c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/842f72c47cf5ac93a5c64fed8c2a6d16a8346b3a))
* **agents:** the project manager triages new tasks with the server model ([be1e314](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/be1e3146a2f1c1bd984989589c319bd86dd6dc63))
* **agents:** the thirty-fifth batch: the company view, tuning a role playbook, the dispatcher's model guess ([27620d5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/27620d5ffe72bbab3c6e3ebbc031c3a6ab686e5d))
* **agents:** the thirty-second batch: same-named fields asked, live view tabs, tag.create and search filters ([513b657](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/513b6577093156bad7a486eb42d46aa3a13cde1e))
* **agents:** the thirty-seventh batch: pack starter rules and tags, one agent per role ([49e8ad9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/49e8ad9a9f5d269db34befb2b704e1a6bf761830))
* **agents:** the thirty-sixth batch: clinic playbooks and the company blueprint picker ([33a72e4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/33a72e4bc648e4ee9a7e0f7e68eac6c5439ec372))
* **agents:** the thirty-third batch: role playbooks, role prompts and skills, the dispatcher in suggest mode ([f8c51d2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f8c51d24e66106f9f7eb1f8087b6bd0f6a9fbc04))
* **agents:** the twenty-ninth batch: replies in a thread, doc versions, a timesheet week, uploads ([6437177](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/643717774a69903fa3ca401ac9e6c1ec8683738f))
* **ai:** a daily AI budget for the workspace ([7717341](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7717341234135fcbbb19c705791f47fce8307974))
* **ai:** show why a planned view was not made in plain words ([c550781](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c550781834aa878f84f69358f33cdd697d78a550))
* **ai:** the Ask box plans with the server model ([bf259ef](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bf259ef091893b5b7a97dd3f404dfe32176b4562))
* **ai:** the Ask box plans with the server model ([7b8642e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7b8642e9a1f8417d54b79533aeca6eb558d07e07))
* **ai:** the generator's plan can add starter automations, switched off ([0acb48a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0acb48ad9ebbe850c7080d71c97bf7009e36f12e))
* **ai:** the generator's plan can add starter automations, switched off ([04a9692](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/04a9692adc0dd1016e5fc69d9282765936f73652))
* **ai:** the generator's plan names and sets up its views ([2ac1421](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2ac1421d22ed7889d0fc492678de9d8fe24370a3))
* **ai:** the generator's plan names and sets up its views ([991aee2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/991aee20b25f64b8afa99859f4777a35ebe7a5e2))
* **ai:** the generator's plan uses the shared plan card with part ticks ([6f3aaa9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6f3aaa9a60622ebf444d689084086de5739943a8))
* **ai:** the project guide answers where no guide is stored yet ([ed4d9bb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ed4d9bb877e4bbf38d4e92967e5ab7cd8123c91d))
* **ai:** the project guide answers where no guide is stored yet ([ed33bc2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ed33bc22e45c2da391477e935d973be34b95af69))
* **app-connections:** own place in the main menu, read-only view and localised copy ([d90a3b8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d90a3b8f2e4c3f79ca668c623152860f8eb4a65b))
* **app:** the app can be installed and its shell opens offline ([687b099](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/687b099d8493113d46e1150911e0b03c5b721f93))
* **app:** the app can be installed and its shell opens offline ([43b02ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/43b02ba26cbad3f9ac4110ab3627352ced6390ff))
* **i18n:** label the five new blueprints and their teams ([69006dd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/69006dd9f36c51ccbbbd219fcfc3a76811671a6f))
* **i18n:** words for a tag an agent asks to add ([be7eb95](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/be7eb95efc37b887bed4e3810dbd6a8ae9f4278a))
* **integrations:** app connections, and GitHub pull requests linked to tasks ([1f10b75](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1f10b756eb012298706e4ec71f0831d6209f9f3b))
* **integrations:** app connections, and GitHub pull requests linked to tasks ([17c8c29](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/17c8c295beba7883f1b48275fe4c6fdde3690c63))
* **integrations:** connect GitHub in one click through GitHub sign-in ([aba889d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/aba889d013332e6d98d2d9d4ee364da051f74daa))
* **integrations:** connect GitHub in one click through GitHub sign-in ([6eaf60a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6eaf60a4d6bbd507deb1443d5c26b2a3fab674dd))
* **integrations:** each project picks its own GitHub repositories ([db959d9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db959d9205a4804f009fd47165d4292e239a3f33))
* **integrations:** each project picks its own GitHub repositories ([2b50d23](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2b50d23215675858a83333e207c8143231309de1))
* **mcp:** a tool reads a task's GitHub pull request ([aa740f0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/aa740f0bfb4e8da8389965cd292938b63c62bc08))
* **mcp:** a tool reads a task's GitHub pull request ([f967d11](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f967d110f0d7794f816219716e52bc29dc2a35b2))
* **mcp:** connect your own AI works out of the box: the AI tools are on by default ([bfb7996](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bfb79961080f3cade610cf1b97461615c1d439d6))
* **mcp:** create a project tag on approval, and search by tag, priority and field ([d8d0e0a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d8d0e0ab1cb18e85bed218f13d07413f468b6559))
* **mcp:** dates read as the person's days, and a tool lists saved views ([1d96b66](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1d96b6665abd622ff23ee7c37f8ef32bb0395b1d))
* **mcp:** read day arguments in the person's zone and keep view names unique ([c04ae5a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c04ae5ac10f55ea37daf5e8886b0212486e7345f))
* **mcp:** the ai tools and mcp oauth are on by default ([fca0409](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fca04097dd58522bbeb92bb9f196b81bba989035))
* **mcp:** upgraded installs keep the ai tools off, and taint routing is shown read-only ([184c091](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/184c0915e4d9f121c5c69e54aa82ec008aeed876))
* **packs:** a pack proposes its playbooks' fields and routes on its tag when a type is missing ([4c8830b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4c8830b11a203921c64414c64461abb7ddc4b31c))
* **packs:** a pack proposes its playbooks' fields and routes on its tag when a type is missing ([25e1efb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/25e1efbadcc873512687602db3ed685104836555))


### 🐛 Bug Fixes

* **agents:** a batch takes the step names an mcp client lists ([2216b9b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2216b9b122eb724823c85fe4afbba8b30a65954a))
* **agents:** a broken role playbook is skipped and logged, not fatal ([0fa74a7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0fa74a7335f810e488c64ccdd7a26905eb386dce))
* **agents:** a claimed role item shows its held mark with the manager off ([95b482a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/95b482a90301567847109bb30d386404294b214f))
* **agents:** a comment result without mention ids announces no mentions ([47fe98b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/47fe98b001f76d4dd7a3010475da3aee2f1332ea))
* **agents:** a failed or slow model guess sends the task to needs routing ([b38f6da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b38f6dacac1b1a2e4e9f777aaac5c7523ef38108))
* **agents:** a model guess is only ever a suggestion, its reason shown as plain text ([0d7d38a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0d7d38ada3d18a61a4fe776e3e121d503d8badc3))
* **agents:** a paused project says so, and the sidebar catches up after a hidden tab ([60bdc43](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/60bdc43834b3c8c5d400959cbed0c1ba0ab04b66))
* **agents:** a proposeOnly change in a paused project is refused as a pause ([0795b13](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0795b13c78c9e87d60b81034881851a57cbf94da))
* **agents:** a role's routed tasks reach its queue, filtered by role ([1b0008b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1b0008b9e48004681468dfa55a58b4a10913f290))
* **agents:** a supervisor with no name is named through i18n ([e13e3f6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e13e3f6337a0e849916c88595fb72451a4e2f0ea))
* **agents:** a team pack widens only the agents it made ([fc1b182](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc1b182a46db727ac5858d8718f3aa8bb8f58ba7))
* **agents:** a team pack writes all its projects or none, undo stays inside the pack ([3da2d1e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3da2d1e05819995031d7bb5909181525c617182a))
* **agents:** a value for one of several same-named fields is asked, not guessed ([23f159f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/23f159f478a64bfcee50559684dcb8cc154d38d0))
* **agents:** a value only a text field takes does not pick it over a typed field of the same name ([ac9c74f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ac9c74fd79dcfc636c49b566e0ecb6b205f49700))
* **agents:** a view approved elsewhere shows in the open project at once ([995a36c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/995a36cdebd1285282e91fc09c2ecbc058a91b08))
* **agents:** a view approved elsewhere shows in the open project at once ([9bab5bd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9bab5bde7d24f73af4d9ce1448a6656c56944edb))
* **agents:** agency roles get unique slugs, names and hyphenated teams ([b711a71](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b711a718563c5cd54d02e99b31bda2b309062872))
* **agents:** an agent's date change moves the tasks waiting on it, as the gantt does ([e889081](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e88908105eab969950c0b4dd667bffbb05152981))
* **agents:** an agent's role is kept in its versions ([ee26368](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ee26368961bf8e46ca69a1761449898359bb7886))
* **agents:** an approved subtask is made, and an approval that made nothing says so ([879a1b8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/879a1b8b689750da816ebf89801645bd27f46e96))
* **agents:** an approved subtask is made, and an approval that made nothing says so ([9c6d6e3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9c6d6e32b490dde4e008118e6f0b7ce6eed9ab9e))
* **agents:** an edited role playbook reaches every instance within a minute ([83eb8e2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/83eb8e2a555cc01f323410bbf9d58ae68e3bc6bb))
* **agents:** check a role claim and a re-route against the row as written ([8c0abac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8c0abac9fbc54abac8babc0b4d2b1053c2661def))
* **agents:** construction roles get a team and a project planner slug of their own ([150a9fb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/150a9fb19adb24085aa7cd8db0c91d5a0f418989))
* **agents:** drop the clear of an agents cache key nothing reads ([dce2cbe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dce2cbe90628cf85e6fb2300242fa1337edd04db))
* **agents:** each role keeps its own queue claim on a shared connection ([03e7bb7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/03e7bb7315db51716178c6d4d081de26aaeccc23))
* **agents:** each role keeps its own queue claim on a shared connection ([69fc8bc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/69fc8bc7106dac4afd0174f7ad0593261829fceb))
* **agents:** education roles name their team in lower-case hyphenated words ([99e24e0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/99e24e0bbcfbbbd8c8a115d98def8abe2886df5f))
* **agents:** every routed role takes its work from the queue and marks its optional tools ([8ab3563](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8ab35630b4cfd5aad818984768b7694000f0028b))
* **agents:** give a pack's agents their role's playbook tools, queue tools included ([3a5d2ae](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3a5d2ae8c552db99e7fdcaa6b5a2c690976f0a93))
* **agents:** held marks read the claims once, role rows included ([d77280a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d77280a9c47f40223532e77924e747d07f4375be))
* **agents:** hold role claims to routed items and drop them on re-route ([d78c5e6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d78c5e61a1d79449c1f520fb376907a5625d59dd))
* **agents:** keep running or edited pack agents on undo, drop unused role skills, audit each agent ([2202ff6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2202ff69730fe61f2a821136fd7dea7c4721111b))
* **agents:** label the agent created audit event on screen ([7e35137](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7e351378d94a06f243cedad71a8fa4f90b533dc4))
* **agents:** let only an agent manager create or remove agents through a pack ([ba8101a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ba8101a89f7fe1e4a41d72e96f6531b1746166f8))
* **agents:** match a pack's tag approval by every stored form of its project id ([acae72b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/acae72b8f4a01771a1e786ff7fc879817a77962f))
* **agents:** offer a role when a few of its tools are missing, and say which ([f453b5a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f453b5ae9847873fa1a3995d58dcf6e10583d699))
* **agents:** only the connection's person or an admin approves always; home counts own approvals ([211691f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/211691fc95b13c6968f5493e7393640abc43eaaf))
* **agents:** only the connection's person or an admin approves always; home counts own approvals ([72a73ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/72a73ac80d8f9249cc116f0f5fcdd1d7eb2c5b5e))
* **agents:** pin the triage cursor ids as an agent setting and word triage in plain terms ([c5c09c2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c5c09c27794aab5c41fa02d9af069edb37f2857c))
* **agents:** plan a whole team pack before writing, and take back what was written if a step fails ([e2b115d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e2b115d7b1cd42823c1f7f2353ba756b2f47f52b))
* **agents:** point every blueprint role at a written playbook and flag the rest ([d1ad320](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d1ad320d0ac612e2117cdfd5d4698a20b3af50ee))
* **agents:** professional services roles get a team and slugs no other blueprint uses ([615b942](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/615b9428d5d540da20b02d2efbe237970794da27))
* **agents:** reuse and widen a role's overlapping agent, read every one, one pack change at a time ([b8e5a01](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b8e5a014a6192b4d36917c6ca7cd5e1d75db837d))
* **agents:** roles take routed work from their queue and are offered when a few tools are missing ([d2a4bdd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d2a4bdde8f42ba225461e4b9823ba80df450040b))
* **agents:** routing rules offer the company's priorities as tasks store them ([fc84a5f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc84a5fcf719d79a1a8cdbd8a477101ee4eb5b20))
* **agents:** say a starter rule waits for its proposed tag, and add it on the next apply ([2db4f07](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2db4f074c282567ce8b89da987aa8dc67c292d3f))
* **agents:** say only you were not notified when you name yourself ([ff6a149](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ff6a149d08509547aa8ee347979e1131dad627a2))
* **agents:** show an outside app with its host and an app mark wherever it is named ([9d9abc2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9d9abc2a76a2ccade4459877478072b67d6af6a3))
* **agents:** show me a list grouped by a field by its name, or the one view to save ([fc8675b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc8675bc1567594c79cea7f234cc9551dd6de0bd))
* **agents:** start a pack's agents paused, with no mention trigger, and say so ([eb1ed5e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eb1ed5e49cb8adb13dfe5924823752ed4e8ef169))
* **agents:** store roles get distinct names, hyphenated teams, no timed reminder ([a0bd1da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a0bd1da95c031c77af84b28f9e681e6e0b9b613b))
* **agents:** tell a proposal and a new doc to who may see them; name an app by its approved name ([258e568](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/258e5684a5988769e94f36033fefe6b621780d28))
* **agents:** the company view reads again after a switch of company ([3488bc9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3488bc931d6074916d0397cd3fc315560629d653))
* **agents:** the dispatcher card framed, IT company named, the accepter shown, a role sees its queue ([1301cf0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1301cf04470e9ea411a53ff6f3b11960be767637))
* **agents:** the dispatcher leaves done tasks alone and leaves decisions to leads ([6039ef6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6039ef6d804f439145ef7feff79750ca669d583f))
* **agents:** the flow board counts a backlog past the rows it lists ([6a5db38](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a5db3840a6460496bbb03ea07e24637102cbc0a))
* **agents:** the inbox and the docs list read again when a proposal or a doc arrives ([ede7555](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ede7555333b023a09688ff6fb57f80fa7effe4a2))
* **agents:** the reply notice is loaded when a reply is sent, not with the agent actions ([d7a0a29](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d7a0a294f925da5b8f4940e938df27077c9a4d51))
* **agents:** the role playbook editor hides itself while role playbooks are off ([2028108](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20281084590bb784f0a0d924a135aed7dc08d72f))
* **agents:** the roles list answers someone outside the members with no role ([f5a37d8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f5a37d8b5f5316ec3971dd154269364638c164b5))
* **agents:** the team pack picker offers only projects the person may change, up to 50 ([9f7bca6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9f7bca648f9a16f0b9b360a7ca6e178d534db41b))
* **agents:** the thirtieth batch: AI-1 run fixes, live Inbox and Docs, an app named with its host ([4267234](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4267234925d232f5f240f4bb53795b175310a0eb))
* **agents:** triage never pays twice for a batch and caps daily spend without a budget ([8ced0e4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8ced0e4ba147ed005d22711e63960ef202159b07))
* **agents:** trim narrating comments, translate the role separator, drop an inline style ([2a18645](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2a186457186b47f45f6349412dbee9cb9ac60d66))
* **agents:** undo a team pack from what the server recorded, never from the client's lists ([413df8a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/413df8a29f0524d42fcb14f7f7fd8a87eb1a2f93))
* **agents:** undoing an agent's list or doc comment asks the web app's delete rule ([f363088](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3630887b6000c37da08cd11f0cf1234fd4c5040))
* **agents:** waiting tasks follow their own project's rules, the card and the undo say what moves ([1baa723](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1baa7235c1a9a4a795d29b5cddfa822e01250568))
* **ai:** ask plan sends the sentence as the request and words skipped steps by code ([60ad4dc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/60ad4dce2bdf613e0b4bd2aeeed56b31fe4b7c4f))
* **ai:** cache budget limits for a minute and check the pinned model's price ([85cf140](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/85cf1403178e5ac63a4a631f22985d094f84e3c2))
* **ai:** every server-key call counts toward the budget, and a failed read refuses ([054726f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/054726fe38f612d7aefc1f009b6b2da216f2c4b8))
* **ai:** every server-key call counts toward the budget, and a failed read refuses ([0f5fafe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0f5fafe54ee9a50e55022a9997adc7964b6130d8))
* **ai:** hand the fetched team packs to the blueprint picker ([e5b7fd8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e5b7fd8826ac3cd2c18ac18e16e2e69244429d08))
* **ai:** hide the team set-up link while the dispatcher is off ([4815f41](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4815f41db428c844c1746de1f30cf8ea664d3c7c))
* **ai:** mark left-out parts in the generator's list editor and count only kept parts ([a83f673](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a83f6737fba1ac621052ebd5dd217784f64282fd))
* **ai:** raise view reason codes at the source and tidy the generator's views ([7801058](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7801058f502ca5b582b4dd30beff23654974a944))
* **ai:** show team labels in the company org chart ([7fa50e7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7fa50e7ab9aaaf1234e834dca91fa380296b2015))
* **ai:** show what each starter automation will do and drop the ones a person cannot make ([acb9c13](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/acb9c1363cfc9e85cf2e047206ea6ae345ca9688))
* **ai:** the budget holds every AI call whenever a budget is set ([a5298c8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a5298c84189859f966a29e966b228ad902be5c05))
* **ai:** the generator checks create rights and builds the plan it proposed ([827af85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/827af857375dc4a0c70fd22cfa784588bce7b079))
* **ai:** the generator checks create rights and builds the plan it proposed ([3968b93](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3968b93e501421f1b82fc0f13379444cf25d568b))
* **ai:** the project guide skips a run with no person to read as ([de9c8ed](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/de9c8ede266bfdb722a8abb0117e3737a26dddcd))
* **app-connections:** accept the new place in nav preferences and expect six simple places ([03cd71a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/03cd71a965fe9a573e1cd9747372e9e29a6c6874))
* **app-connections:** keyed event ledger, full paging, rate-limit waits and hub rows ([2d30e7f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2d30e7fc53e076e4a1dea0928f426e1d8c1f58a9))
* **app:** find the people picker by its new title in the e2e specs ([a0a7c22](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a0a7c22c72bc005150cc68184684990caf2d07d2))
* **app:** what a newcomer met in the first run ([401e85a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/401e85afc8ccba2a97c03a9ba6fb10f508d52420))
* **app:** what a newcomer met in the first run ([60dde1d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/60dde1d09be73bd4819becfc7b7a5e5e1066eb99))
* **comments:** a comment an agent writes raises the task's unread counts ([1cc3e7a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1cc3e7a592a37009170b63858ca4435c393b26b2))
* **comments:** a comment from your connected AI counts as unread on the task ([dcd12a7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dcd12a70a47bbe1b6c89ac2f75ba3ad788eceed4))
* **comments:** a comment your connected AI writes shows at once in the open task ([748b1ee](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/748b1eef7c84cd95a6a8a1227ed9123179e0f18e))
* **comments:** announce a comment an agent or automation writes to the open task ([f051d5b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f051d5bb26de92224aab801d398f18defc733035))
* **comments:** opening a task's comments reads them, keeping the new line in place ([f382e6b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f382e6b13724b70af81ca84e73298f6547a7d818))
* **comments:** place a live comment by its id, never by its author ([83eb195](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/83eb195ed1f996ae1a5122a05f7a3be28ebaabc2))
* **custom-fields:** a formula made after its values is worked out at once ([f7ca60c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f7ca60cc90e41e7182f2e46c0781fae3476d370f))
* **dispatcher:** agents are refused before the off switch, and its task routes are mapped ([b4a3ac9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b4a3ac9e3317fec53372f1983743f6a1136b70f5))
* **dispatcher:** an accepted suggestion names the lead who accepted it ([635a0fe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/635a0fe90e8d3d6239a9ab23c5a3dd89301b276c))
* **dispatcher:** the card framed like assignment rules, blueprints named through i18n ([726967f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/726967f8d3e93392f06735ba2f5954589792d9b5))
* **dispatcher:** the model guess reads a workspace's edited role text ([e0b8e8f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e0b8e8f31500bd10018e10465f3a82f1ebf4e3a9))
* **home:** keep the team's proposals out of the waiting step ([fc6cf2e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc6cf2eea9f34a0fcb654598397d451aedbc5fea))
* **i18n:** label the clinic blueprint and its teams ([cdef142](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cdef142fc34b96913b61dbfe7b6189f3282fcfe0))
* **i18n:** spell the ecommerce blueprint as E-commerce ([ef1cf7b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ef1cf7bf04ec735fc957c1d06ded6e471006d391))
* **i18n:** word the issuer error without the setting name ([8e4f6e3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8e4f6e375583625d39a03563aa9827f0db98126e))
* **integrations:** allow only api.github.com from the card and clear refusals the list now admits ([e7eea52](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e7eea523db42b8a54f010cd05df111e10d3c8dda))
* **integrations:** finish GitHub sign-in on the signed-in page ([5c15682](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5c15682fe6926d2f2ce627dd499493e12c3923dd))
* **integrations:** github says when the server may not reach it, and an owner can allow it ([944c7de](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/944c7de0e586a28baeccb87b0f4cb6402f72b611))
* **integrations:** github says when the server may not reach it, and an owner can allow it ([8402bab](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8402babe45f2bfe6fffb656bad9db8e7c325a840))
* **integrations:** one shape per GitHub row, pair-level mapping writes, per-viewer errors ([49ea1ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/49ea1ac2a0c9eba5cddd656e60c5c940157080a6))
* **integrations:** revoke with the issuing GitHub app and don't hold disconnect ([3d40da5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d40da5870656c808894ca500545cfc159694b5e))
* **integrations:** the GitHub card is one Connect button that goes to GitHub ([376478d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/376478dfb8b418a2e874a45ab36e8cde86db58a1))
* **integrations:** the GitHub card is one Connect button that goes to GitHub ([63d2bab](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/63d2babbf2e42e23212e148165e6abb57cfede5b))
* **list:** unread comments show as a chat count on each task row ([1fc70ee](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fc70ee2e31cfa8df7d056e61a78bcbd348aadde))
* **list:** unread comments show as a chat count on each task row ([5710b8e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5710b8ed757c0f3442054f128ce093cb3893c666))
* **mcp:** a batch is checked against the connection's actions before its changes run ([199724f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/199724f89ed60a1836e348c7444655b38aa63337))
* **mcp:** a mention in an agent's task comment reaches the person ([25fa1e4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/25fa1e4f0c1bbca5d3721a5d9475575e57b2d094))
* **mcp:** a mention in an agent's task comment reaches the person ([e9ef5ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e9ef5baa79cc6300af5dd2a43c28cd0e70e40932))
* **mcp:** a time entry with no start never defaults into the future ([2e8ad3e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2e8ad3ed520a06d2fe0571f08f9379ea801cd209))
* **mcp:** a time entry with no start never defaults into the future ([56f5edb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/56f5edbf39038be68bf9ef99ca40a1632b9e2ef7))
* **mcp:** a workspace-wide write is checked against the token's projects first ([4b203f0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4b203f09b494eece1220449ef5f75fc2ee7d24ac))
* **mcp:** an unexpected tool failure gives the client a general answer ([c74f765](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c74f765345b80684a72a6297a59e11dc5f09f87a))
* **mcp:** approving a new doc asks again for its parent doc and the workspace ([511fb1c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/511fb1c7b69209e654aff74625cc2ab3450f6962))
* **mcp:** dates read as the person's days, and a tool lists saved views ([8c44e0f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8c44e0f0958b4a49f801de500c1f26105b50c3e8))
* **mcp:** every comment tool reports who its mentions reached ([4d70075](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4d70075f926984083e7315da717a1c4358800484))
* **mcp:** every comment tool reports who its mentions reached ([a5cb91d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a5cb91dabb0fbedcb476b1ed7fe0eb60589e8046))
* **mcp:** fewer needless holds and conflicts on a person's own AI's writes ([6e029ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6e029ac6257271c9e607d9b78c58b2248985d220))
* **mcp:** fewer needless holds and conflicts on a person's own AI's writes ([a4cf0ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a4cf0ba0c2081470fcee44ddade6ba109c57964c))
* **mcp:** keep an agent's read current after its own bookkeeping write ([0f52819](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0f5281946e5b62b456036477e27cb9ddef8d2d02))
* **mcp:** list, setup, automation and goal writes need the manage grant ([c751343](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c7513435d1260912233c459c0701209e24e57c50))
* **mcp:** members list shows the people of the projects the caller can open ([f25e6e3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f25e6e3dd783080389408582d386527d1fbe5cdf))
* **mcp:** narrow list reads, approved-change reads and link moves ([5eac904](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5eac90499a176d7d60625c15b9f8017a95176f08))
* **mcp:** read search filters from open projects only, and add or remove a tag once ([c2c694e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c2c694e6ddb9ff57547cdacabfc553b43ae4a556))
* **mcp:** the pull request tool answers one way for a pull request on no readable task ([92bf80e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92bf80e885bdbc770f68c67961276460f69ad2c4))
* **mcp:** the pull request tool follows the task list rules on every path ([84f35c9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/84f35c9bc48709381b703af1554cfa30449400f3))
* **mcp:** timesheet days end on the next local midnight, and time is not logged ahead ([e3b7679](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e3b7679c5614e8e8c4e0a7aa626e964c1bf33e22))
* **mcp:** timesheet read follows the web timesheet's list and project rules ([3999ca7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3999ca7cf4bb65a5dd77b3d45f114824be8d73c7))
* **mcp:** tool access follows the same rules as the web app in every case ([02a43a9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/02a43a9925d31ece4bfdf984e6f805fbab45b327))
* **packs:** a blueprint pack brings its starter rules and tags and turns routing on ([8dce7d4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8dce7d42c475afaaf74d37b5d27e2bfa7fe9fbd4))
* **packs:** a blueprint pack brings its starter rules and tags and turns routing on ([7c333f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7c333f7e5b3d0ace9ce4f235a6598a298c2baec1))
* **packs:** add waiting tag rules without the pack lock and keep routing while a pack remains ([20d30c2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20d30c21e227ee6d0596a516a42428bc0b37af2f))
* **packs:** merge dispatcher writes onto the latest revision so concurrent ones keep each other ([7960aaa](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7960aaa29b293d93ecc02eabac89dbf8c3617f36))
* **packs:** skip fields a person declined and keep fields an applying approval makes ([b6416df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b6416dfece1c7f025e350404725fa5d84167c4a4))
* **packs:** unchecked saves take their own revision and undo removes rules recorded late ([f2a018d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f2a018dc61a7138345a5c14f2650439fdac5ac53))
* **projects:** a view added elsewhere shows in the open project's tabs without a reload ([6a8f092](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6a8f0920aeb879bbb2e88d00de0e56157c3389fb))
* **projects:** the projects page always offers a new project ([fcb367d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fcb367d6f6db21d20704f75991ee2b3d14a8c485))
* **projects:** the projects page always offers a new project ([8dd76b3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8dd76b3034856f31fede67aea41be08a2f631dde))
* **projects:** the sidebar reads its project list once after a hidden tab reconnects ([e69f8da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e69f8da9d934989956ef5e3e77739f8e76edc128))
* **workflows:** a hand-over deadline counts from the hand-over, and a retry hands over again ([2b89acf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2b89acfbaf7475ae76a6e3af5220071a10509329))
* **workflows:** a role hand-over takes its task back however its step ends ([22890bd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/22890bddef2a897b873ac6bac05f90b1d85ede1c))
* **workflows:** templates say when they cannot be installed, and a skip cleans up ([d7cd2e7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d7cd2e7af249fc6259c55405126d3130b5c7a5bb))


### ♻️ Refactors

* **agents:** keep the batched own-proposal rule beside askedFor ([06ebcb6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/06ebcb637e2a2c1bae05bc2accc0cf7c9ea5c326))


### 📘 Documentation

* **agents:** it roles read field dates per task and set incident priority ([7618062](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/76180626a72457cdf78d297a9049d72365d812d3))
* **agents:** manufacturing roles state status limits, schedules and the dispatch handoff ([98bc57e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/98bc57e30d8494731e2918656d3a99061698d080))
* **agents:** manufacturing roles take work from the agent queue ([576b294](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/576b29407d97fe4f609cd187b27b0d8c9c607c40))
* **agents:** name the queue tools in each manufacturing tools section ([7e91ae1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7e91ae17b66c4e0168bef3c0f1f9f38eb55e8d7d))
* **agents:** role playbooks for a manufacturing company ([2a91e70](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2a91e70556ef2bb2f47c751e8bda28877c22bfd0))
* **agents:** role playbooks for a marketing or creative agency ([40c9d7a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/40c9d7a1e243e60dcd426278b296d257e52b5bae))
* **agents:** role playbooks for an it company ([56f7eac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/56f7eacac9ee68681c85f7962db710da205604fc))
* **agents:** role playbooks for clinic administration ([5a138f1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5a138f14298623af5af50a36768050d1de53b0f3))
* **agents:** role playbooks for construction ([a9a60a4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a9a60a43633c0c5be684641ec96ba3401bbe7046))
* **agents:** role playbooks for e-commerce and retail ([777ac1c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/777ac1c515116e273bb93b7b061b99dee4ff8b58))
* **agents:** role playbooks for education ([6777320](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6777320d844d84bd457abdda2dc1fd4d868f68a2))
* **agents:** role playbooks for professional services ([ccc56ed](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ccc56edc447751b081be9c2ec11b5e956ef3c7d9))
* **agents:** the roles the blueprints named but had not written ([51ac781](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/51ac78122c862d6138ae320471ecee1cdb9e4490))
* **agents:** the roles the blueprints named but had not written ([a465c4b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a465c4ba61123048c339a507fd37443835af8b8b))
* **agents:** the thirty-fourth batch: playbooks for five more industries and the team packs guide ([9657e74](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9657e746de785cff7a5af178397a937e249d1bb1))
* **ai:** measure AI-1 again, three runs each, on build 852 ([c048bdd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c048bdd68e98c40ae0f4050044f0ea07f5d2d8d4))
* **ai:** measure AI-1 again, three runs each, on build 852 ([64f12d5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/64f12d5eefb64a06d7fa1b7da298c9facd72d7e7))
* **ai:** plan for AP-490, the wider project setup and the workspace agent ([96ca907](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/96ca9076a9d953a91a0efa5e7299d5d2e273e093))
* **ai:** plan for AP-490, the wider project setup and the workspace agent ([29a30f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/29a30f7bf96c541ae601d5a6462e5ee1beab87e6))
* **ai:** the AI row names the gaps fixed since run 2 ([d17bdaa](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d17bdaaa3b1ff6aac68714ff95f7e46082a8cf26))
* **ai:** the first newcomer run, an AI newcomer on path B ([57bef22](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/57bef22c88bd91d6df9868b1dd88064ea418014a))
* **ai:** the first newcomer run, an AI newcomer on path B ([19468d6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/19468d6bb3ff518c4135573a2618a9f0481a5640))
* **ai:** the scorecard's AI row from the two measured runs ([11d4233](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/11d4233a8e0b324b397618a90b922117803c96af))
* **ai:** the scorecard's AI row from the two measured runs ([6083d71](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6083d7148a232fa27fd4fa04459093eeac04a359))
* beta log, API docs and progress for builds 836 to 852 ([daf1aff](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/daf1affea0d4569cb0e5a8aee6267aad7aac8d5d))
* beta log, API docs and progress for builds 836 to 852 ([5c074d3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5c074d3e46e9d5fae0cd42585e2f0d656e07e5ec))
* beta log, API docs and progress for builds 853 to 861 ([1a01f25](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1a01f25f8c307bdf78c28554176527f16e471fce))
* beta log, API docs and progress for builds 853 to 861 ([3c9fb9d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3c9fb9d9e11df2aff1b5697b986c82d6dd18ebb5))
* beta log, API docs and progress for builds 863 to 866 ([641297c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/641297c4ea3930149a4f587273463bf6b10b8bdb))
* beta log, API docs and progress for builds 863 to 866 ([87993c6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/87993c664559a2cd311a3cda4cba0ad8089fa3f0))
* **guide:** group roles by team, describe team packs, no model guess yet ([d897619](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d897619dca3b158002b989bd589c32d5a3e960c6))
* **guide:** name all seven blueprints and the prefixed roles, drop the stale [#1585](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/1585) note ([bed29b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bed29b5bbadde6f07099f67f910053672fa8acc8))
* **guide:** team packs and role agents ([5fba33b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5fba33badab58542fddf43dcbd653b53429c94cc))
* **mcp:** tag.create and the tag, priority and field filters of tasks.search ([f3112f1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3112f12fb8bc0408eec92fd03c0a7623e4d3a91))
* **mcp:** the ai tools are on by default, and how to turn them off ([ee9aad4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ee9aad41a47ce30bd242dccf8085feb0352c723b))
* **packs:** measured run of the Manufacturing pack on build 852 ([0b88269](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0b882694834269015ef678c257c1d164b11c35f6))
* **packs:** measured run of the Manufacturing pack on build 852 ([a31e5bc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a31e5bcdda3ab604d383d192ef2ad54e4f181a59))
* **tasks:** builds 816 to 819 in the log, the AI-1 results and the 048 plan ([86b9721](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/86b9721297fe01519397dd4b5044c75d6b7ea690))
* **tasks:** builds 816 to 819 in the log, the AI-1 results and the 048 plan ([7f32aea](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7f32aea398434b6312fddbb9009ce080ad893476))
* **tasks:** builds 820 to 822 in the log, the 047 and 048 progress and the handoff ([a2f1774](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a2f177454fdccfc30ca1d25bba1a4ed97c277e54))
* **tasks:** builds 820 to 822 in the log, the 047 and 048 progress and the handoff ([03a0aec](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/03a0aec7689fbd9422c9528b4c4bf8da035c9bcb))
* **tasks:** builds 823 to 825 in the log and the API reference, 048 progress and the handoff ([6b8d6c4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6b8d6c490317c2835b8d1e68105539e40c91189f))
* **tasks:** builds 823 to 825 in the log and the API reference, 048 progress and the handoff ([55e532a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/55e532ac1be6abb80077c73e494ee12b75f54366))
* **tasks:** builds 826 to 833 in the log and the API reference, 048 progress and the handoff ([1fc6b85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fc6b857cc4ca70802373944e489629582514807))
* **tasks:** builds 826 to 833 in the log and the API reference, 048 progress and the handoff ([98672f5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/98672f5e207478e5b9c3cd54bfc4534f37db4aea))
* **tasks:** keep the 046 working notes out of the repository ([3bac7eb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3bac7eb6cd5c51f4c61bb7692a5796d20d59048b))
* **tasks:** the first measured run of a team pack, and builds 834 and 835 in the log ([0a9be2c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0a9be2c245ba1716a868afc93235d510c61d8f10))
* **tasks:** the first measured run of a team pack, and builds 834 and 835 in the log ([7fc5aec](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7fc5aec6aefc67a973f8fed14adaa84606302737))
* **workflows:** the hand-over deadline and retry in the readme ([45ef610](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/45ef6107a64457a2e4292bac3ed6b05bae117302))

## [14.36.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.35.0...v14.36.0) (2026-10-06)


### 🚀 Features

* **tasks:** stop pre-assigning the creator on new tasks ([a14900d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a14900d146c4be1b1a428e851ca3a5d0a9c4c061))


### 🐛 Bug Fixes

* **auth:** stop appending stray characters to member invitation links ([b89bdca](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b89bdca775c2eddc293ffefe1ab6d307a5e2af22))

## [14.35.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.34.0...v14.35.0) (2026-08-26)


### 🚀 Features

* carry subtasks through bulk move, and add both convert actions in bulk ([92b0098](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92b0098cf9cb0316be0c3b255abcacdf4f86ef29))
* **tracker:** tell people the estimate was passed, even when tracking is not capped ([8abb21c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8abb21c0ee799bc8b33dad2cf075834bb6039bd0))


### 🐛 Bug Fixes

* show a dragged-in subtask straight away instead of after a reload ([1fe8323](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fe8323c540be6b2c81b01bee34aca57e262ff22))
* **tracker:** the task type icon was invisible on the running-tracker header ([e43b962](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e43b9624318bef999405d17b59495caccd94a6dc))

## [14.34.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.33.0...v14.34.0) (2026-08-26)


### 🚀 Features

* close the 13 first-run experience gaps ([b883526](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b883526ccff03c981e30891401733642b445179c))
* the demo project is split across three sprints with subtasks under them ([bf31fc7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bf31fc778d0ee1665d4f2a9e9f0591a85d0c2b54))
* the demo project now looks worked-in instead of empty ([85857e8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/85857e8a2218811288479f90743dbda8281881cd))


### 🐛 Bug Fixes

* demo project views lost their names, and its tasks now teach properly ([f6d04f4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f6d04f49e4304bf24a291e038efa4d425f0cfbdd))
* leave MONGODB_URL empty in .env.example so the wizard's answer wins ([4bcdc6e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4bcdc6e7ffb6ffb61826b70441fd8daac15c3fa4))
* new tasks could not be created in the demo project ([a6843a7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a6843a7822960d94ea9401ce14572d8a71f76c22))
* read the real project and task requirements instead of copying payload shapes ([c9eac49](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c9eac495b99ed5610755e742a1f23eafbdde9204))
* the demo project was never created, and the wizard skip bypassed the backend ([2c352ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2c352ba9b28a68aeaefce00535beb66293684481))
* the demo project was only populated when no setup answer was given ([a4b9365](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a4b9365abf160e1cf6b0b75151a9b766ec3dcf13))
* the installer's database answer was recorded and then ignored ([b710f7c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b710f7c61b747b259248e930c6a4d1e2c35526ba))
* the permission catalogue repair no longer runs on a live company by default ([c8ede23](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c8ede2324f5af7ed272b292c0a7c3f56a0c372a4))

## [14.33.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.32.0...v14.33.0) (2026-08-24)


### 🚀 Features

* declare the Scrum lifecycle fields on the sprint schema ([12fef70](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/12fef7059d9b9badeea2e623fe70314a46c4e879))
* icons for the sprint lifecycle menu items ([4b78387](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4b78387232321453a7a5d71f2e1105bf2d287600))
* run a sprint from the sprint list ([6b2cc79](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6b2cc79256ae04c43a249dfaf631d1b4cab4568b))
* sprint report, and velocity that can see scope creep ([8159d27](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8159d279e4c0ab60596e5950d12659ce3707f17a))
* start and complete a Scrum sprint ([b04daa1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b04daa17733884c62282d58d65cca75c1ce53f1d))
* the project backlog sprint ([f7e0eb9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f7e0eb9e3a37e02f1a1f8bca2bfbb7160815d08b))
* warn about unfinished subtasks under a finished parent ([9c84f38](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9c84f38b74c76b74e1db4ba0de5aaaaa0d23f486))


### 🐛 Bug Fixes

* completing a sprint took the server down ([67e93c9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/67e93c9274ffc2ef4789f74bec820274425aebb8))
* draw the burndown against the sprint's real box ([2657197](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/265719788457b0592f5286d4dc3ecd9f3c8d05aa))
* keep the backlog and folders out of the burndown picker ([f76b51d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f76b51d5706200ba8f7bae40f477e61f86e5e6a1))
* show the reason when a sprint action is refused ([0b54343](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0b5434328f0eb07b7f6ba1c345a05f2ba42f1264))
* stop the sprint state chip breaking the header layout ([f2ec129](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f2ec129e86f32431bd59ac4a792bd638f5a50afc))


### 📘 Documentation

* manual test cases for the Scrum sprint lifecycle ([82e42a3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/82e42a3441960f305e4a2b91fb5c484161798e48))
* test cases for the whole Scrum sprint feature ([0ea0162](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0ea01622711fce4c82866ddeb4ea746bfbe53171))

## [14.32.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.31.1...v14.32.0) (2026-08-21)


### 🚀 Features

* accept a file upload on a public form ([5d1361c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5d1361c231fb1d32c32321751d2a1648b1d76b6d))
* add the forms builder view ([d6b5d2c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d6b5d2cdca93fb0718093c5dc2a116b2fb3dc888))
* add the forms module ([a3dab80](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a3dab80ab3e041958b925d3a85f26fe69dc68eff))
* let a public share point at a form ([db37147](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db371477fdab8d154143ecf1b9a505aa12a78580))
* open a submitted file from the response table ([388bc14](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/388bc1441b444bf1f38e94b823e0066c64c704de))
* register the forms and form-submissions collections ([77d94e9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/77d94e98148ef9657ab9d36690c678d4855fec11))
* register the forms view in the project view switcher ([9218250](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92182506c9f32d087e5b79e60c4371c63af54d91))
* show a parent task's estimate as its own plus its subtasks' ([b94a891](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b94a891d8409912d75bcc33028d9e9300d0c2897))


### 🐛 Bug Fixes

* give the sent-confirmation room above the form ([83b75c7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/83b75c759dff94821806f5e6fb11340117ed6249))
* re-take the snapshot when a live form's settings change ([09c911a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/09c911aa52ee703e92564f25ccb71edf2ee824fa))
* refuse a submission with nothing filled in ([4b7b8e0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4b7b8e004118921ce385e150b3af8c23f4f22002))


### ♻️ Refactors

* drop the resubmit-button setting ([f03dab7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f03dab70dfa62d3047d873ba0c8d249a787c4344))

## [14.31.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.31.0...v14.31.1) (2026-08-19)


### 🐛 Bug Fixes

* **public-share:** keep a link that carries a port ([c4a84ed](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c4a84edabde26485e2f792fece14ad8f0518d2b3))

## [14.31.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.30.0...v14.31.0) (2026-08-19)


### 🚀 Features

* **create-project:** rebuild project-status on the task-status structure ([747833a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/747833aa4caedbe5d34f1d142417a84f052818e4))
* **create-project:** reusable template-select form + mobile stepper ([fc4bc39](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc4bc395636b0564bcdfdf7fa34007d67de91b4a))
* **create-project:** status drag-by-icon + desktop status-step fill ([df7301a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/df7301a540b804eedb5e3534aabf0693b59c21d7))
* **docs:** add Docs as a project view ([ba65d1a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ba65d1a9a658456efb34665595c532a38ca5641e))
* **docs:** open the first doc when the Docs view loads ([90de697](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/90de697d18b640ce2dae05a0977093d53cd3af31))
* **public-share:** fetch doc pages on demand, and make the twisty work ([deaad31](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/deaad315369f7edbcc2d75dfb9da600af6d5ead3))
* **public-share:** render video embeds and checklists in a shared doc ([111dc9b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/111dc9b690a4bc5242a9bfb18b4da334f4eab2b6))
* **public-share:** share a doc's sub-pages and rebuild the reader UI ([c5e91db](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c5e91db5ec5541d4a01a805dbb69ef6515e872d1))
* **public-share:** switch shared pages without a reload using CSS :target ([1747fe6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1747fe69d7b46681ad178b904f36e50ca4849466))


### 🐛 Bug Fixes

* **docs:** give a link with no scheme an https:// prefix ([d27c06c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d27c06c07eee9b994564338ba82cfbdbba5fa1f6))
* **docs:** rebuild the Docs view when the project changes ([0cee2bd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0cee2bd1f1284949fbb4af4fa8bc5acc16bfce6f))
* **task-detail:** render uploaded task-type icon in the title header ([515b02b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/515b02b0e2822bc3da3ea0fa6682900d3bd5d992))

## [14.30.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.29.0...v14.30.0) (2026-08-14)


### 🚀 Features

* **ai-assist:** show tokens and cost on the generated plan ([586f55a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/586f55a02ba336f57e2f5ba9b8a9961d8826e842))
* **ai:** apply the company planning rules to generated work ([a61e799](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a61e799ac1f2a0bc519b3100515656411bb70366))
* **ai:** drive every AI feature from LLM_PROVIDER, and apply the company planning rules ([cb89f9a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cb89f9a6b66c35709b41f04dd16b432e0ff8e60a))
* **task-type-icon:** add coloured boundary box and hover tooltip ([7d00a49](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7d00a4921427eb77b856047fef0e817f7d7f0517))
* **task-type-icons:** offline icon library for task types + migration script ([815c80b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/815c80b95f0db6c52362bd7c8edfd7638bdb9b12))
* **task-type-settings:** fix icon overlap, fill height, drag handle ([44f976e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/44f976ef8a3a813d9dc667e9a691ac2a45e925db))
* **task-type:** fill wizard task-type step; shrink-to-fit lists ([e637431](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e6374317e54afbad0032a0287b429f038369a203))
* **task-type:** mobile responsive fill for task-type config ([9afe3d9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9afe3d9ed9318bb4a5bff6084d4d3fe53a562e46))
* **tracker:** show library task-type icons in the time tracker ([f1cc33b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f1cc33baf3a400f40db76ccacef13bbc6700efab))


### 🐛 Bug Fixes

* **ai:** give plan generation an output budget that fits the models ([e4cb1fc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e4cb1fcb47b49ec0aeb3b1a92156c57989f940cf))
* **ui:** stop the sprint hours chip overlapping the share controls ([91e7f37](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/91e7f3791f486a1d6b9a1e2891631d02654ab3af))
* **ui:** style the confirm button on the bulk delete and archive dialogs ([6ee08f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6ee08f79fdc69ffe782957de852407e24563410e))


### 📘 Documentation

* **claude:** make Rule 2 tiered and collapse PRD into task.md ([64b51b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/64b51b502a3918d39f613b87cd5d7798a64b8442))

## [14.29.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.28.1...v14.29.0) (2026-08-14)


### 🚀 Features

* **chat:** audio and video calling in main chat ([8525584](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8525584bcfc93cc020eef81ee3ede50a4bdbd491))

## [14.28.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.28.0...v14.28.1) (2026-08-14)


### 🐛 Bug Fixes

* **sprint:** archive and restore a sprint nested in a folder ([e694c12](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e694c12abd0f778ed497b97defd8a8c64280097f))

## [14.28.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.27.0...v14.28.0) (2026-08-11)


### 🚀 Features

* **sprints:** show planned, logged and overdue hours in the sprint header ([3700dcc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3700dccdb9eb3cb8205ada0778c92c98e4c5dbf3))


### 🐛 Bug Fixes

* **tasks:** keep the default assignee after the create row resets ([200ea4a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/200ea4abbc68e846dce789e3c3091056e43ef1e3))

## [14.27.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.26.0...v14.27.0) (2026-08-11)


### 🚀 Features

* **dashboard:** add the Overdue Hours column to the Tasks Summary card ([7c5d5a9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7c5d5a9102432f330747cefc34693a0e1ce3a135))
* **dashboard:** match the Tasks Summary card to the Workload Timesheet ([56febde](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/56febde9b091c8396482eba6afbab7139d01e340))

## [14.26.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.25.0...v14.26.0) (2026-08-10)


### 🚀 Features

* **dashboard:** per-person hours, status defaults and paged drill-down ([aea493c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/aea493cd3e79bc35f013b42bf7605d8706425d7d))
* **webhooks:** scope integrations to their owner, and page the logs ([68a3ce5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/68a3ce5942af21b164aa4019c2fb2b2c5c04e784))

## [14.25.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.24.0...v14.25.0) (2026-08-08)


### 🚀 Features

* **tracker:** make the estimate-hours cap a company setting ([6cb6ba6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6cb6ba62a9f4ffef49e67c60dc60a12ed9e53337))
* **tracker:** show the app version, and release 5.1.5 ([eec8f85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eec8f856f63da3f95c0c9f0e1def6efd23862680))


### 🐛 Bug Fixes

* **projects:** search the whole project, not just your own tasks ([17fdc27](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/17fdc272b404c406ec2f7517c74daa698b45bbe3))
* **tracker:** logout no longer blocks forever on a stuck offline queue ([6680600](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6680600f1173da60dda20557fe4b822084e9a4c0))

## [14.24.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.23.0...v14.24.0) (2026-08-07)


### 🚀 Features

* break Tasks Summary by Status down per person ([386cd6c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/386cd6ccdb232c8b45a1e0b61cb6f625550a1f92))
* docs module — linked docs on tasks and read-only public links ([b0a2132](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b0a2132b3bf760ecb1edf91795d7b6e361491a57))
* **inbox:** filter Archive by notifications or mentions ([a50cd0e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a50cd0e1a8f9777029979f37075f91c3aa655225))
* **inbox:** unified inbox for notifications and mentions ([0327fbf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0327fbfaca5ebd4d21153adc25f2b1a72d33a98f))


### 🐛 Bug Fixes

* **inbox:** show who acted, clear rows live, and land on a real tab ([2b9457f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2b9457f98d28673e429874ea39bb6d277fb1ab28))


### ♻️ Refactors

* **header:** drop the bell and @ dropdowns for the Inbox ([31ee0d7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/31ee0d7a34a7ce1c8244b0d787932dce8fa57e7b))

## [14.23.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.22.0...v14.23.0) (2026-08-06)


### 🚀 Features

* **dashboard:** add a Tasks Summary by Status card ([bdaa211](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bdaa2112c27b8299b844233cd11b20e72ace0d8d))
* **sprint:** show total estimated hours in the sprint header ([f840b85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f840b85c61d45393071490b537c1fa4421bf1d85))


### 🐛 Bug Fixes

* **dashboard:** send milestone card links to their own project ([da7f56f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/da7f56f1f298bb994d59ebd0e5bf492ba88f2d52))

## [14.22.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.21.0...v14.22.0) (2026-08-04)


### 🚀 Features

* **attachments:** attach files from Google Drive and Dropbox (AHE-3838) ([8de543f124a420354eb149115e4e2677a21f25e8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8de543f124a420354eb149115e4e2677a21f25e8))
* **attachments:** add "import a copy" for cloud files ([5371f1e96f101b44677126ddd66376751c3dea88](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5371f1e96f101b44677126ddd66376751c3dea88))
* **cloud-storage:** per-user OAuth and picker tokens, private to each user ([081575e9152de119983300078f070500c3a255c4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/081575e9152de119983300078f070500c3a255c4))
* **cloud-storage:** show the full setup checklist per provider ([0bcf8521ab4584f90984537fc85591cb7c9aaea3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0bcf8521ab4584f90984537fc85591cb7c9aaea3))


### 🐛 Bug Fixes

* **ai-assist:** list sprints inside folders in the Plan with AI picker ([ce6e55dab1db81039b04a3219b9c7b23027e79a5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ce6e55dab1db81039b04a3219b9c7b23027e79a5))
* **ai-assist:** build the sprint list on open, not as a render-time computed ([cfc12e5c6f957478dc9c78a62d8f1801379e95ee](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cfc12e5c6f957478dc9c78a62d8f1801379e95ee))
* **attachments:** derive Drive previews from the file id, no API call ([2b8f8e530c826f0790aa352bcdeddf6ebda3c5b1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2b8f8e530c826f0790aa352bcdeddf6ebda3c5b1))
* **attachments:** reject non-http schemes on a linked file's URL ([495891181e2b7b325f827a360fe50fbc4da2506c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/495891181e2b7b325f827a360fe50fbc4da2506c))
* **attachments:** use the provider's real thumbnail, not its type glyph ([4c7eb26e9b05515bd706a3233f1df69d93513c4f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4c7eb26e9b05515bd706a3233f1df69d93513c4f))
* **cloud-storage:** crash in the thumbnail handler's catch block ([099934b53c2d3ffe802322e416fd2882e2299744](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/099934b53c2d3ffe802322e416fd2882e2299744))
* **cloud-storage:** error boundary so this feature can never crash the server ([390103162df6548618be88a786fe0dc732abc7b8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/390103162df6548618be88a786fe0dc732abc7b8))
* **cloud-storage:** make credentials per-user, not shared per workspace ([7af69b3d1dca656119bb751aefc9c167cd5392d8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7af69b3d1dca656119bb751aefc9c167cd5392d8))
* **cloud-storage:** pass setAppId so drive.file grants access to picked files ([638a41ce40db97e04437611f7c4343de8faee75c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/638a41ce40db97e04437611f7c4343de8faee75c))
* **cloud-storage:** pin the Set up button top-right on every provider row ([6cca97644c284e5d9b7db82d9b57f3d256b87d93](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6cca97644c284e5d9b7db82d9b57f3d256b87d93))
* **cloud-storage:** return to the origin consent started from ([1f786dc053515920429b610dbc224e113f9d76f9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1f786dc053515920429b610dbc224e113f9d76f9))
* **epics:** compute epic progress from tasks instead of a stale counter (AHE-3853) ([48613c8fdfd8a9e17c104e88e89969402476b6df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/48613c8fdfd8a9e17c104e88e89969402476b6df))
* drop the dimmed backdrop from the reminders popover ([2ae9a88fc79f33ea5ddfc270b34deda1119e4b01](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2ae9a88fc79f33ea5ddfc270b34deda1119e4b01))


### ♻️ Refactors

* **cloud-storage:** configure providers on Settings → Integrations ([ed66cd501a478e50cc9e253ddf029fcc29265a12](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ed66cd501a478e50cc9e253ddf029fcc29265a12))
* **cloud-storage:** anyone may connect their own account — no owner/admin gate ([af0fee16e4454ed06da088666709c2d5c054beb4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/af0fee16e4454ed06da088666709c2d5c054beb4))

## [14.21.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.20.0...v14.21.0) (2026-08-03)


### 🚀 Features

* **clips:** rebuild clips as a popover, add convert to task, simplify recording ([23209c9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/23209c934ba73b3b308b13ec78b6e65c5e511450))
* **notepad:** rebuild the notepad as a popover with archive and note editor ([fb1fb87](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fb1fb879ed9a2b62fcc7a326bcc59efd90dadcf2))
* rebuild the main chat module with its own UI and fix live delivery ([e2df6d3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e2df6d3c5d0d7c232d2111aee0b0e99cb7a95441))
* **reminders:** add general-purpose reminders with notifications, email and attachments ([0bc2618](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0bc2618f965d8829eb63dbe3477702da8ee34ce5))
* **reminders:** add "Assigned by me" view for reminders raised for others ([ec30a08](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ec30a088ea20ec7c04c068c40e314ab19e281094))
* **tasks:** self-assign new tasks by default in the inline create row ([68ca920](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/68ca92090497347864bd0d6eda0e339268ea74ec))

## [14.20.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.19.0...v14.20.0) (2026-07-30)


### 🚀 Features

* add read-only permission level for task estimated hours ([1c85018](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1c85018f31dc5e6deb4fe16af42f5ac4f976db0d))
* add Talk to Text voice-to-task with uniform header icons ([3d9a981](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d9a981f971de1e4ff11b39566f14b4ae9fa74a7))
* **project-skills:** expand the seeded skill catalog ([956346d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/956346d1caa16648100827b6691e868dd19b64cd))
* **skills-select:** add search filter to the skills dropdown ([d53fd03](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d53fd03bc22182b5146f496eae7d5146c07d0318))

## [14.19.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.18.0...v14.19.0) (2026-07-28)


### 🚀 Features

* **project-dashboard:** add role-scoped Project Dashboard view ([7cae5ef](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7cae5efa7ae87417057b0224a3d86562222ffbab))
* **projects:** optional proposal id on projects ([#412](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/412)) ([76e635e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/76e635e25ccf883fd4dfb1bc23b62207070edba8))
* **projects:** representational "app not enabled" teaser blocks + unlock checklist ([5b8f62a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5b8f62aac8d890361caab9fbe7053c4a380f7a20))
* **projects:** required skills on projects, managed in company settings ([cee4590](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cee459054762c92f0a1c085088d29fcf2103231f))
* **projects:** required source field with Upwork proposal id rules ([3386e2c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3386e2c9c69c0b3e5d4cbd18671502150532838e))
* **tasks:** reason prompt on estimate change + TL timesheet flag ([42088ff](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/42088ff8d2c5138c9d43e83b458c8635b1da1882))
* **tracker:** persistent alert when the tracker auto-stops ([f3d7624](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3d7624d1e2c6ee3e92c87753dcd1bc514d5364c))


### 🐛 Bug Fixes

* **chat:** harden main-chat authorization and fix reliability/perf bugs ([3f9d4be](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3f9d4becde0c25fe8958dea3e681acad4acb87cc))
* **projects:** center and constrain the time log tab app teaser ([e09c679](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e09c679e81dbcfa0c189bfd14782208022e0ab81))
* **projects:** translate the AI wizard proposal id labels ([6880c0a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6880c0afbba5a4e15c717f19e29fbe4d67d733be))

## [14.18.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.17.0...v14.18.0) (2026-07-25)


### 🚀 Features

* **tracker:** gate tracking on task estimated hours ([fe4101e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fe4101eb2b06f5d465e6582c316a12432979239c))

## [14.17.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.16.0...v14.17.0) (2026-07-23)


### 🚀 Features

* **tracker:** custom idle notification via a shared notification template ([c937681](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c93768187da9bdc7e720605a43049884e6f57d16))


### 🐛 Bug Fixes

* prevent comment count overlapping the project view tab label ([ecfb350](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ecfb350b85ddeec4db095f77ba126e376a59e3bd))

## [14.16.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.15.0...v14.16.0) (2026-07-22)


### 🚀 Features

* **dashboard:** add refresh button to Task List card ([2b6f5a0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2b6f5a071acd3197c6eec68dad74324a07e2dfeb))
* **projects:** compact project sidebar header and "+ New" menu ([3157419](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/315741975bfed3ebda577ac37573a7548c1c74b4))
* **projects:** move view switcher to its own row + lighter header ([65361ef](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/65361ef6c353843b624f919cb633f972ccd8d358))


### 🐛 Bug Fixes

* **dashboard:** base achievements on-time on last worklog, status fallback ([32c780b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/32c780bb1ffd2009cdd89a05f459dc8571946562))
* **dashboard:** count on-time via last worklog when status flip is late ([4abd197](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4abd19730400bb7e3e0d7513c7de8986fda9a899))
* **dashboard:** exclude chat tasks and zero-evidence completions from member cards ([a159d52](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a159d528308073f6dc61401a01558af2058d16de))
* **dashboard:** relabel achievements 'Needs Improvement' tab to 'Over Estimate' ([00d2ea5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/00d2ea5ef87f9a7d8f70483b4461653a85c64858))
* **kanban:** clean up card checkbox and drop task type from board cards ([baa4c7e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/baa4c7e04c198a6d24f7e565dfecb21c7459d624))
* **projects:** only grow view tabs on hover when the user has the view menu ([c4e5488](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c4e548889e4c89247734998710efa6a187572c6b))
* **projects:** stop the filter search stretching when the toolbar wraps ([ef47b9c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ef47b9ca76df58cbe9b17f102efc23c568ce2346))

## [14.15.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.14.0...v14.15.0) (2026-07-20)


### 🚀 Features

* **dashboard:** all-projects toggle for card project selector ([3d8d639](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d8d6393d496af1f77ca2bfb46df35bd7dff0a77))
* **dashboard:** project scope selector (all/include/exclude) + wire personal cards ([837a75c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/837a75c9083d0c336442643b939e9e5ed4afc121))
* **dashboard:** project-scope selector + time tracker UX/deep-link improvements ([fa513ff](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fa513ff79d5182b1f83423b1c0e8f84736f59c13))
* **dashboard:** roll out project scope (include/exclude) to remaining cards ([0ab39a9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0ab39a940fd48c318d53a2193f58f3d4a8ba0c5e))
* **tracker:** collapsible Today's Tasks rows with grouped totals ([acecc66](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/acecc66c4495e0c2f6ff9fc8f67fe7134d664206))
* **tracker:** compact start sheet, running-screen polish, open-in-web ([6e39a02](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6e39a023dc4b0849eb39d7208acfaa6d91938505))
* **tracker:** hide Start Tracker on completed tasks ([b320866](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b3208665bcadb5bd6ac2b2e2e114ac3083e88fa8))
* **tracker:** notify on idle instead of auto-stopping ([94b14ae](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/94b14ae087c983c8f97978bf429a19151779bdea))
* **tracker:** prompt on deep-link start while already tracking ([692cf6b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/692cf6bf714a623c332a14b01d8ea53b47971e0a))
* **tracker:** toast when the Start Tracker deep link doesn't open ([b79502b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b79502b459f576435882f97ece5780659c54918a))
* **tracker:** toast when the Start Tracker deep link doesn't open ([fd03f1b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fd03f1b4bd98da4700dc46cc6ddac9f2ad9ad5db))


### 🐛 Bug Fixes

* **dashboard:** address CodeRabbit review on [#387](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/387) ([9fe8d2c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9fe8d2cb2acf12aa40dd3e8a06d50ee6b21c455d))
* **dashboard:** correct my-achievements ownership/completion and add projectpulse project filter ([f331718](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3317186ff30889a891c525394876eaed7d314fb))
* **dashboard:** free resources pool from store companyUsers, excluding deleted/admin ([5f80e4e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5f80e4e3ea750f9656be4b2688e479e25dbb0ddf))
* **tracker:** exclude soft-deleted tasks from By-Task search ([9d49423](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9d4942384eb1ad703a1a1e8fb24f748c145a3079))

## [14.14.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.13.0...v14.14.0) (2026-07-17)


### 🚀 Features

* **tracker:** deep link to start a task in the desktop tracker from web ([bb463cf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bb463cf909108f9699812adeda1ee034068aebff))
* **tracker:** edit comment on running screen restarts session ([e900276](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e90027612d2929973ca6159d1e6a4622bf1e2cd1))
* **tracker:** pop-in/pop-out animation for the screenshot notification ([cbe69f0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cbe69f01e569cc5ea409c5073c7e573478ac36cc))
* **tracker:** rework header/form UI, add task search & today's logged hours ([b52313c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b52313c57e91a06dca27538878654061b3a02a7d))


### 🐛 Bug Fixes

* **storage:** getUserProfile returns a valid signed URL ([b52313c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b52313c57e91a06dca27538878654061b3a02a7d))
* **tracker:** address CodeRabbit review on [#384](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/384) ([de42749](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/de427491e40a762cd5007a51a52e7904b82e1359))
* **tracker:** hide header refresh button while tracking ([d6f141e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d6f141e737a89b12ebc623f487ed5375412c1e4d))
* **tracker:** replace dead Firebase default task image with local asset ([2991c0f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2991c0f6a8983edd982a2414dadb74db190be481))


### ♻️ Refactors

* **tracker:** use project Modal for the Start Tracker prompt ([f8442f5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f8442f50995684917bdd13482fc4357786bdd8e6))

## [14.13.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.12.0...v14.13.0) (2026-07-17)


### 🚀 Features

* **dashboard:** task-list date filter, ETA links, resize + RBAC/conf… ([fc589f2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc589f2d94776d10bffd1396c2a6b89468ce0275))
* **dashboard:** task-list date filter, ETA links, resize + RBAC/config fixes ([67f66d0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/67f66d02ccb8b9d1618a6784e6aa399a14f61f3b))


### 🐛 Bug Fixes

* **dashboard:** key task-list load paths off merged filterQuery ([591cfff](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/591cfffa4dfabe74192542638163d7d78fa0344b))
* **dashboard:** keyboard-accessible task links in Team Logged vs ETA card ([0ec6fd8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0ec6fd88b68b3d927e7f7dfb6efebebd4ef69d2c))

## [14.12.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.11.0...v14.12.0) (2026-07-16)


### 🚀 Features

* **dashboard:** milestone card due-date timeline table ([c28019a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c28019a8ca98f75c0c2d9fcdd3aefbf1f4ef7921))
* **dashboard:** milestone card due-date timeline table ([a9d2fd2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a9d2fd29ac486717d7fbdd76dfe26e65c1008fb8))

## [14.11.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.10.1...v14.11.0) (2026-07-10)


### 🚀 Features

* add bulk move operation to task bulk action bar ([70ddc8b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/70ddc8bd27baf55307e26c44aa68012d8d1df472))
* **dashboard:** add Owner/Admin Milestone report card ([2afd127](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2afd12742c3eca2d570a0baac60fd4630c7b877b))
* **dashboard:** fix milestone card display + add status filter ([e6dda99](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e6dda9955f13dbad22082283fb3e000bef24d1cf))
* **dashboard:** milestone card single USD tile + period receivable filter ([3b70c85](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3b70c852062796a7a0cae5108cc028b1a2676eb6))
* **dashboard:** restrict Active Projects / Projects by Type / Running Projects cards to Owner/Admin ([422504e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/422504e0e77e14fe3c38d1e56614d6e753a337b4))
* **pto:** 9h day default, working-days capacity, leave-day totals + Total Days column ([b6e7b5d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b6e7b5d2f17ebf18a6c6eb7ec6140198eccf9176))
* **pto:** notify requester on leave approve/reject (in-app + email) ([ee156a4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ee156a44f430611ac3aabfdb4609a6442a01b2df))
* **pto:** time-off table search/filters/pagination, date validation, created column + saved-format dates ([2522c6c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2522c6cdb1263663ff811a69fecbc381a7af2f81))


### 🐛 Bug Fixes

* **dashboard:** pin milestone card footer + responsive tiles + open report in new tab ([bece857](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bece857da490080505f5cd3a9f84980c73a0f51f))
* **pto:** drop the month date-range from the capacity label, keep the working-days count ([b5c6afc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b5c6afcf8f27bd839b3e72eba7893e2204ac67a7))
* **task:** remove permission gate on story points field ([563fc3d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/563fc3d38ff2b1ada471051d87f1b2c68097dfed))
* **tasks:** re-sync sprint counts in real time after bulk move ([01c3b76](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/01c3b76bc63772ec9d2523fbe8c70375c1e91329))
* **tasks:** update sprint-count badges in real time on bulk move ([8063ebb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8063ebb414aee2de65a9872187f0a8624db5f123))
* **views:** remove duplicate legacy gantt and timeline views ([4856bf2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4856bf2cbadb4d81985fc17ab331fb3ebcd710e9))

## [14.10.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.10.0...v14.10.1) (2026-07-09)


### 🐛 Bug Fixes

* **header:** hide the integrations item in the workspace menu ([f2289e4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f2289e48d3b51b6b22acd9aebd79800f4f9d4db0))
* **header:** hide the integrations item in the workspace menu ([7993276](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/79932768fc8ae53c64c115c5d806f957ac97f055))
* **pto:** add reason column to the time-off table ([eeb7832](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eeb78328faf93c012db55c092f054977cf6fc60c))
* **pto:** restrict leave types and add reason column to time-off table ([a33e346](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a33e346bb4e90c83acd0a8c87f28d6ce16b810f7))
* **pto:** restrict time-off types to casual, privilege, sick leave ([58620ae](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/58620ae625312301636aad8408641e7b4e0d9cb3))
* **pto:** show the requester's name in the admin time-off table ([9e8f5df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9e8f5df7918a37178300b786c23d2495ee240435))
* **pto:** show the requester's name in the admin time-off table ([c5db565](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c5db565a9ec99b8305ef9f2eeb232aea8f54de53))
* **settings:** hide sso, scim and audit log from the settings sidebar ([769976c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/769976c096c5e64d3788f44180358e763be8c185))
* **settings:** hide sso, scim and audit log from the settings sidebar ([9480e44](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9480e449302c2e4cebf714513066efbe2c747238))

## [14.10.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.9.0...v14.10.0) (2026-07-08)


### 🚀 Features

* **ai-assist:** richer task plans — few-shot examples + reliable sub-tasks/epics ([1c67031](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1c670312214e0fc9ac777b35baa02ed9f7e9bb4a))
* **dashboard:** member self-view cards + role-based template routing ([edf6761](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/edf6761d1f9dd7ef17986d43222da21d29230048))


### 🐛 Bug Fixes

* **ai-assist:** count sub-tasks in the sprint task count ([5cad5d4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5cad5d4001718fc73c0c91c52a045f79519711a2))
* **dashboard:** harden taskMatch filtering + review polish ([0787ffa](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0787ffad91ba1d663a0b4f39f0ae00728adb2c4c))
* **docker:** build multi-arch on native runners instead of QEMU ([eb06909](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/eb069095c9de5a170e35dc13625223c923d399de))


### 📘 Documentation

* design spike for de-risking the shared default Sprint (P1-1) ([713cc30](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/713cc3081c0ac21be8b7a09145bd13d50d3fddd1))

## [14.9.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.8.0...v14.9.0) (2026-07-07)


### 🚀 Features

* **dashboard:** add "Is Not" filter operator and fix Free Resources exclusion ([2dc1d88](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2dc1d88183b9084e37abfb237a59da8e280d4b37))
* **dashboard:** export/import dashboard layout via a settings menu ([81016b0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/81016b02a6e64e62ca5c37cebf8d666fd192359e))
* **settings:** auto-close inactive projects (AHE-3798) + admin access to settings cards ([e9c219b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e9c219bc950a19a67fab72492b1afb45dc47c990))
* **timesheet:** per-company opt-in settings for daily time-log reminder ([07a1726](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/07a17260b6f7577aac6e8dba1e174e70c5614f98))


### 🐛 Bug Fixes

* **auto-close:** query projects by createdAt, not the non-existent Created_At ([fc19e66](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fc19e66d597e06e545934e58b641c92f6cccb970))
* **auto-close:** don't swallow activity-check errors ([29629b0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/29629b028792a2e9603ce03d4e183d6f02a34ea6))
* **deploy:** husky prepare must not fail npm ci when .husky is absent ([df758b9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/df758b98ac103d37f9bf95cfa773e3f37e4850ea))
* **estimate:** require a task description before generating an AI estimate ([54e91ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/54e91acd3cbf407d2002d309998a84f20653f63d))
* address CodeRabbit review nits (mongoose require + shared ASSIGNEE_FIELD) ([ecb9ef2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ecb9ef231739a6679b8f21ef8a37f8cab5573427))

## [14.8.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.7.0...v14.8.0) (2026-07-03)


### 🚀 Features

* **dashboard:** add Project Progress cards (AHE-3789) ([49b8f5c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/49b8f5cb0ebb4d84e83081b0b0e2069994c00a06))
* **dashboard:** add resource-utilization cards ([9156045](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9156045a5089be347220aabf45c530857df15369))
* **dashboard:** on-leave card, project drill-downs, global date range ([e945234](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e945234e05ba2b545842b511c38204fabc0ff65f))
* **dashboard:** tracker logged columns and on-leave ticket links ([afc32cc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/afc32cc8ca8ecb48187bf5c3429007bba3863730))
* **settings:** distinct nav icons for security and integration menus ([d50aca7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d50aca7e9139fd2b67a904b2e91a988bab34db17))


### 🐛 Bug Fixes

* **dashboard:** resolve CodeRabbit PR [#328](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/328) findings ([d8c888a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d8c888a46abc34b5668c81f039f8f71b0e8dd39f))
* force lf line endings on husky hooks via gitattributes ([e7568d1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e7568d15346c09e99be78ad0cd48fad5c29b798d))
* **mail:** harden Nodemailer transport + accurate errors (CodeRabbit [#328](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/issues/328)) ([7d8b44e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7d8b44e75be6bce2022bf6a90d84343e8db91f41))
* rename LiveWorkTableCard to ActiveWorkTableCard to avoid key collision ([4ba6297](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4ba62978a1fe1a733cd024664c4b6f86dde9715d))
* skip husky setup when devDependencies are omitted ([52c184f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/52c184f1e9001ff4356b27ef7b9fe0a511923880))
* use npx to resolve frontend eslint in lint-staged on windows ([fda8faf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fda8fafa71b100201180f4a89c0783e242c8af1e))


### ♻️ Refactors

* **service:** use nodemailer SMTP transport in service.js ([a34c55b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a34c55b03da9386e251189a25920ffcae9121a5e))

## [14.7.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.6.1...v14.7.0) (2026-07-01)


### 🚀 Features

* **ai-assist:** add Tasks-only and Sprints-only modes to Plan with AI ([a46093b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a46093b77ff223b65c8755f1a08c5a8a21c9a31a))
* **ai-assist:** add AI-generated sub-tasks (Advanced toggle) ([8851f3f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8851f3fc3a3503e26cbd3d6f4f103ec3bc5c0df3))
* **ai-assist:** add task links, epics, and custom fields (Advanced toggles) ([7283a10](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7283a10f1b7758faf75aa5c76ac6bccdc4279326))
* **ai:** add "Add to description" mode to Write with AI ([c87e735](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c87e735224dd44cf4722dfd662558601605036b7))
* **installer:** dynamic first-run setup, no default user ([d4af596](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d4af596620ff991618b687558ffde764f51ea84c))


### 🐛 Bug Fixes

* **installer:** remove License Key step from setup wizard ([4bf0b00](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4bf0b00d8c7124887f45e1e956c2fe3e8fdb11aa))
* **logtime:** show real date in tracked-time activity log (was DATE_undefined) ([bc5cafd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bc5cafd02d600e5e3964260ba6233769844475be))
* **projects:** align empty-state CTA buttons into a consistent pair ([6fce7b9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6fce7b904776b89129d2456ac85592505a757e98))
* **task-detail:** accurate subtask progress % for parents with &gt;35 subtasks ([1da89cf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1da89cf8a74f8ae311093c924ec0333cfcc0d435))

## [14.6.1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.6.0...v14.6.1) (2026-06-27)


### 🐛 Bug Fixes

* release-please auto-tagging and duplicate docker builds ([10920f7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/10920f7424d58ce0483f0486c3304423c10395d5))

## [14.6.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.5.0...v14.6.0) (2026-06-26)


### 🚀 Features

* AI Assist — plan sprints and tasks with AI for an existing project (AHE-3777) ([20685f3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20685f396b08f8f3fa94e995f7e3c851378628e9))
* AI Assist — richer task plans and hide the list-view "Suggest Tasks" link ([0065682](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/00656822db4b3ff589db1e4cebbf12b18a53c4f2))
* Subtask completion-percentage badge on parent tasks (AHE-3776) ([3d4ef75](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3d4ef756f6692083ea75e34f74d34f517cbce508))


### 🐛 Bug Fixes

* AI Assist — show AI-created sprints and tasks live without reload (AHE-3777) ([85e5441](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/85e54413fb4b898d6ef7fc3028bf012a825ddba9))
* Email — send via AWS SES instead of SMTP/Resend (BUG-041) ([0dac7db](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0dac7db0983c21b3ca9fdbbf73be4e589b4e93f1))
* Projects — force-hide the list-view "Suggest Tasks" CTA in production ([b29d6b6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b29d6b6ee755de012a15aab33574fe5146b37496))
* Projects — keep the filter toolbar on a single line (AHE-3783) ([59c13c4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/59c13c4e790ba5c5726b5b28dfb6c6961670da45))
* Projects — filter actions were hidden on sub-desktop widths (AHE-3783) ([8c0a9a0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8c0a9a0fb4f4607699c85e7302212ddd136a5f63))
* Projects — make project view-tabs responsive and readable ([7e87e1b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7e87e1b3d5111afb0cce51bddb49d9bd9530bddf))
* Notes — resolve notes by authenticated user + modern Notepad UI ([a17024b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a17024b572bbaa335f62840b57c27699c117f703))
* RBAC — remove SEC-01 guest-role scoping that broke dynamic roles ([3ad3b9a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3ad3b9a8a71733b4012c8dcb6239c25b5a76a61a))
* Timesheet — tidy the User Timesheet header toolbar layout ([fa250ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/fa250ba42ee3cf7b7a643db84ba11b8ffc43c43c))

## [14.5.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.4.0...v14.5.0) (2026-06-23)


### 🚀 Features

* admin, security & access module (SEC-01..08, v14.5.0) ([e499150](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e4991500f3e19c1d2f038da083717b7840ef7ece))
* **ai:** dedicated "Write with AI" for descriptions (generate/clarify/preview) ([1c359ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1c359ba1bf55f202e7773e054db41e90e0221133))
* **ai:** dedicated "Write with AI" for task/project descriptions ([2c0a2c6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/2c0a2c62000cb7d0b65962e3b376d9ec66e528d2))
* **audit:** audit log viewer in Settings (SEC-04 frontend) ([e845d25](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e845d257999561b3ca405d48273b12c71e72d1df))
* **audit:** tamper-evident audit logs with retention (SEC-04) ([20ac6d1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/20ac6d151422da89cd7ae025b998ce4bbc7f2b19))
* **clips:** global multi-purpose clip recorder + my clips library ([5bb7069](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5bb7069dbe2fe55aecbd4782d47f98a7b08f9762))
* **clips:** global multi-purpose clip recorder + My Clips library (COLLAB-04) ([de6003f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/de6003f8c058592dba9f6b8b0e21be009d5c44e7))
* **clips:** minimize-to-background recording + safe close + leave warning ([0cba1e4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0cba1e46f170d03fc1f7ffde982101e74c7ccc90))
* **clips:** record screen/voice clips and attach to a task (COLLAB-04) ([ad051d8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ad051d86e64e9fdb4fdaf336c6429fd5b9e059da))
* **collab:** reminders + notepad (COLLAB-03, COLLAB-06) ([43ae61f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/43ae61fc540834c41238e5a94f6b1f07406caae7))
* **custom-fields:** formula & rollup custom field types (TASK-01) ([4cc3d53](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4cc3d535d9255721ffa0f1a1b780e6f5188e43ea))
* **custom-fields:** formula & rollup field UI — builder + read-only display (TASK-01) ([1c46c9e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1c46c9e13df51b2a0b5b861cbd9f8351955146bf))
* **custom-fields:** formula/rollup config schema + safe compute engine (TASK-01) ([0e7025d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0e7025d0688612b5a9f50ce9c2a204450afe863c))
* **dashboard:** 3 new dashboard card types (REP-03) ([b7dc6af](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b7dc6afcd85fa7368709ef55f5a70ad5d834ca74))
* **docs-import:** Asana/Monday importers + live task chips in Pages (DOCS-01, DOCS-02) ([ccee738](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ccee738192f93e635d6b6bbc8e8437c492ed2d91))
* **estimate:** ground AI time estimate in historical actuals + calibration ([bc9eba4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bc9eba41200c8547a37e181b67016243a77895b9))
* **estimate:** historical-actuals grounding + calibration for AI time estimate ([e538992](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e538992e248a63d312c3e244528a0e0b97bf7d94))
* **import:** asana + monday.com importers (DOCS-01) ([3f960ba](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3f960ba383e2d90e74d6294ec8fafd7999817f05))
* **integrations:** automation & integrations track (AUTO-01..07) ([1f05d5e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1f05d5ea8602f7c6d40fb434f9e3e209dba44d54))
* **integrations:** automation builder (AUTO-03) ([5fb0689](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5fb0689cff1ed4eff66a803ba2313ef780c42d8a))
* **integrations:** calendar iCal feed (AUTO-02) ([080bcd7](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/080bcd7130caa9db653059420dab82215f0cd34f))
* **integrations:** connections registry + catalog (AUTO-04) ([51a0609](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/51a0609ed3dda70c17d2a5cb6fbfce088d13e0de))
* **integrations:** custom iframe apps (AUTO-07) ([9f737c9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/9f737c931c06ba292a7f900c0a1d431a6b9c799e))
* **integrations:** email-to-task inbound webhook (AUTO-01) ([18a7793](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/18a7793dc5c477f575f4ac6b8b643804905c4bb5))
* **integrations:** integrations hub + email-to-task UI (AUTO-01) ([33bd3df](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/33bd3df1d59b32e31521a47afe2a0c0b5d0073a2))
* **integrations:** integrations marketplace UI (AUTO-05) ([6928b76](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6928b76c9e12ccb64bbcc9cf045dc2521b36d4bb))
* **integrations:** slack slash-command bot (AUTO-06) ([65588ef](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/65588ef4d495787d649963ca826685127d7d8150))
* **notepad:** personal notes convertible to tasks (COLLAB-06) ([0fd9c0a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0fd9c0a4e8e7dad1180150a6f77fd33d3eb832cc))
* **offline:** work offline + sync on reconnect, app-level (SEC-06) ([685fdeb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/685fdebd355d8941e774d7744b8d254ce2e93f4c))
* **pages:** live task-status chips in docs (DOCS-02) ([0ba0723](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0ba0723c3204c78e715ca6195898abf08f12c947))
* **portfolio:** cross-project portfolio rollup (REP-01) ([3e24cc2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3e24cc293bda3de01e73f760113da6d448f3f764))
* **projects:** "Move to folder" for sprints (non-drag) + live re-group ([46702fc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/46702fc6222ccf50c944b60b22bfcf1b50e22216))
* **projects:** "move to folder" from sprint menus + live re-group ([16b3559](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/16b35598a17ca4881a6e2c51758778e5fc22691a))
* **pto:** time-off / PTO with capacity reduction (SEC-08) ([898f1c0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/898f1c060917175c8382775b02f03a572f3c4724))
* **pwa:** installable PWA — manifest + service worker (SEC-03) ([7c58e26](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7c58e26bc74884c70de13cb6872531b2047cb60e))
* **rbac:** guard task detail + per-project task data for guests (SEC-01) ([5098ca8](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5098ca8ddc4611b54912b987a7f0232f06c09636))
* **rbac:** guest role foundation + project-scope guards (SEC-01) ([8f686fb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/8f686fbc9968667f1767b6d6cb60d63b4d9d3086))
* **rbac:** scope projects to assigned set for guests (SEC-01) ([bf9b3b5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bf9b3b5764c685ded85691d2c469077a9d1bd319))
* **rbac:** scope task-query + comment endpoints for guests (SEC-01) ([55c4f9a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/55c4f9a3b95c96fa83fe8695775810b624ec4d48))
* **reminders:** personal task reminders that fire on schedule (COLLAB-03) ([16037ab](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/16037ab2a60ae012b97fa2f0a40a0a3ebea4f295))
* reports & dashboards module — part 1 (REP-01..04) ([50dc21f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/50dc21f465ea4970224257113ba6e868b35249c1))
* **reports:** add capacity planning / resource leveling report (REP-06) ([54e014a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/54e014ad5f22476958d83127b588486e32bb1eca))
* **reports:** add reusable report templates + duplicate (REP-07) ([3499bd9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3499bd9c5216d3b4aa5e0c742989f33224ce44aa))
* **reports:** add scheduled / emailed reports (REP-08) ([f84cd80](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f84cd804a3f9d533f93eaf3c60ef7915a0900eab))
* **reports:** custom report builder (REP-02) ([bc885ab](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/bc885aba644b85070734e7ab338a5a6169ffc52a))
* **reports:** estimate-vs-actual variance report (REP-04) ([7878379](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7878379e66a53b3a06768b7f637404b146b2ea46))
* **reports:** export reports to CSV and Excel (REP-05) ([48c8bed](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/48c8bedb6c9d99ab6a7299c866d3b05649cf1f68))
* **reports:** reports & dashboards parity part 2 (REP-05..09) ([e82f42d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e82f42dc5055f01993ca70c60c78e4d272a0ca63))
* **reports:** share a saved report via public link (REP-09) ([a8562a9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a8562a9d0aa5dd0f48c8563044e10236ad85b502))
* **scim:** user provisioning via SCIM 2.0, paired with SSO (SEC-05) ([de1b2dc](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/de1b2dc41b3f524ac28c29a12e56d5d404d2077c))
* **sso:** admin SSO config UI + settings page (SEC-02) ([634b0a2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/634b0a2e0930e912ea5418d3ee47c206ed79b768))
* **sso:** enterprise SSO backend with SAML and OIDC (SEC-02) ([3b6024a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3b6024a83062b318627a2e456beb6563b8433cd0))
* **timesheet:** add timesheet approval UI + test cases (TIME-01) ([a1c84d3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a1c84d3da928e90a632a7bb1412f3673d10a9de7))
* **timesheet:** add timesheet approval workflow API (TIME-01) ([a8185dd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/a8185dd4a5a42dddd2ad5a266c594ab3c7228efc))
* **timesheet:** billable flag on time entries + summary API (TIME-02) ([db08f1a](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/db08f1a0fbdf0f870e36805f91b9a8b20bce4b61))
* **timesheet:** billable toggle + summary readout (TIME-02) ([1914f21](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1914f21b41052ac23c5f35ab3a7850c9f54e90e8))
* **timesheet:** billing rates + invoice generation (TIME-07) ([f3a7cb9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f3a7cb9a294955d915507a019dad4e1e8e7c1c6e))
* **timesheet:** daily time-entry reminders (TIME-06) ([80b3ec1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/80b3ec1a523009425721514ae177bc03862ceb42))
* **timesheet:** lock time entries in approved periods (TIME-03) ([496bd17](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/496bd17c52e4ba53196a98c3381209bae3767be6))
* **timesheet:** payroll CSV export (TIME-04) ([e13b340](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/e13b340184d90404a01ae87cd9266d69d672edc7))
* **timesheet:** v14.5.0 Time & Timesheets module (TIME-01..07) ([ef76a11](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/ef76a11fcad1c3ed48497f90302055e362b03226))
* **tracker:** idle-time detection auto-pause (TIME-05) ([80a383b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/80a383bd78b95ad97b3a9e3820273d84c9004890))
* **views:** canvas / dynamic-layout project view (VIEW-04) ([7f8deeb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7f8deeb2343e2cb0002d310551efed05eb7ee7f0))
* **views:** mind map project view (VIEW-02) ([cf0512b](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/cf0512b4071566338cf24bc9899797d302027c31))
* **views:** offline SVG map project view (VIEW-05) ([d68a100](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d68a10064ed3eb1062b41f36b79361aea327d254))
* **views:** project views & canvas — timeline, mind map, whiteboard, canvas, map ([10c5da9](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/10c5da9ffd49d64df4886434b0f08fff7a2a5e9e))
* **views:** timeline project view (VIEW-01) ([96ddb4d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/96ddb4dec280fd36a22c122f2939eb973a909ee4))
* **views:** unique tab icons for Mind Map, Whiteboard, Canvas, Map ([22107cd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/22107cd29ed83ccc2b5a42420085bba76cf427b7))
* **views:** whiteboard project view (VIEW-03) ([65e0af3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/65e0af3603ffd99b8a171a87aa3d5fa994151342))


### 🐛 Bug Fixes

* **clips:** copy link resolves a real url (wasabi stored an uncopyable key) ([15f5eb1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/15f5eb1f0fcf14f273beed0432eb7f406ea47a82))
* **clips:** dark text in recorder + my-clips panel (was inheriting header white) ([d54ac7e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d54ac7edb5925baff97af7e596b533dcedc2c6e8))
* **clips:** disable save button visually + cap recording bitrate ([83e171c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/83e171c21bc95876f40b86c860e9bfce04b064cc))
* **clips:** resolve userId on create/list (staging blocker) + wasabi/font fixes ([b2e63da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b2e63dadef9004d6f852bd0622fdb6433eec7149))
* **clips:** send userId so create + list resolve the user ([b224a08](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b224a0826e493d47e6b03e6fa02a5cdb12a1c276))
* **clips:** small record-clip toolbar icon (was rendering full-size) ([5719dcb](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5719dcb995a08f4da8f0125bddfd7c1a37416d03))
* **custom-fields:** matching tile icons for formula & rollup types ([f5bc398](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f5bc398a48cccd5f50c24db5b2929ebe093febce))
* **custom-fields:** rollup reads subtasks from the populated store source ([04dbb11](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/04dbb11a7f628c37f5fb78da94bd3f75c02dfd98))
* **deps:** make samlify xsd validator optional so deploy npm ci survives ([86057da](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/86057da29419c6347bc30e31a59298071d00cfbd))
* **deps:** make samlify xsd validator optional so deploy npm ci survives ([798c553](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/798c553d2ea0be67ffb12b2fb0e40f840c69e4a7))
* **integrations:** give Slack a live hub section (was "coming soon") ([046abe2](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/046abe234e6903ba863098bd61488ee58f941eba))
* **integrations:** give Slack a live hub section (was coming-soon) ([b789976](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/b789976edb2ec9e1e66b8fb3585557aa23aa3db3))
* **notepad:** white header icon matching the other header icons ([017fb2f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/017fb2f599804361dead940c03e57a1e9ff906cb))
* **projects:** cascade folder to a sprint's tasks on move (breadcrumb/routes) ([6504e15](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/6504e154977be8f7c3d17baf4c118792b9937c80))
* **pwa:** stop reload loop — withdraw the SEC-03 service worker ([780f16e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/780f16e8122aeeef34e3670c29c778cf4564daeb))
* **reports:** hide closed/deleted/archived projects from module pickers ([00e67be](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/00e67be6d83001470a49361c45152968a2dc826c))
* **reports:** hide closed/deleted/archived projects from module pickers ([3edae54](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3edae54acb1d69d01d4f2fdc2581f258ef808c5f))
* **sso:** use a published samlify schema validator ([f4c480f](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/f4c480f092b02c608483564e8c8afecf98708480))
* **timesheet:** compute approval-period totals in seconds (TIME-01) ([3b442f6](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/3b442f6f33579b45a1c4322ff0152a6dad01eac6))
* **views:** de-dupe "+ View" catalog by view label ([21525e0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/21525e0b4e2e404ced8ae42002dcd2db4a80f862))
* **views:** drop "View" suffix from view tab labels ([92c0c8e](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/92c0c8e39e85162fe19f976e0b8adcdbb939266b))
* **views:** resolve "+ View" catalog labels for the new project views ([dfd03fd](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dfd03fda396aa7480b4f056ba8a3bfe413824547))
* **views:** seed missing Reports/Gantt/Recurring views in project-tab catalog ([1fd76a3](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fd76a36e09844a8386edd0f5cddef3f721334c7))
* **views:** stop "+ View" crash on unknown catalog keyName ([4dae224](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/4dae224da4572849d5e9f0228160c1d34a20b4d5))


### ♻️ Refactors

* **frontend:** group navbar menus under Reports and Workspace ([830c1fe](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/830c1fe2eceaa8bfbd4a2f94930542a7209d767d))
* **frontend:** group navbar menus under Reports and Workspace ([039b5d4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/039b5d4a2c637b1678a99d6da83795a4a8757d43))


### 📘 Documentation

* **branching:** merge-commit promotions so release-please auto-cuts releases ([18bb4be](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/18bb4bea463bc2833613627c0cadf89c619d546b))
* **branching:** promote with a merge commit so release-please auto-cuts ([d813073](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/d813073bb940894b28a359e4bf5e601fd371fe24))
* **compliance:** posture pack for SOC 2 / ISO 27001 / HIPAA (SEC-07) ([759bd24](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/759bd240ecb297fa71dd73e58a5523499f761977))
* **compliance:** review checklist for the SEC-07 posture pack ([986efb5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/986efb500952b93579a3681ce456be968d258142))
* **views:** regression test cases for the +View icon-fallback fix ([c6d0ef5](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/c6d0ef54fab27e877a33f1b5d6e9834029ea458a))

## [14.4.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.3.0...v14.4.0) (2026-06-19)


### 🚀 Features

* **agile:** Sprint 2 — integrations: webhooks UI, CSV/Trello importers, action-aware notifications ([#252](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/252))
* **agile:** Sprint 3 — story points + estimation scale, Trello rich import, @mention notifications ([#253](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/253))
* **reports:** Sprint 4 — agile reports: burndown, velocity, CFD + branded PDF export ([#255](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/255))
* **gantt:** Sprint 5 — Gantt / timeline view + recurring tasks ([#256](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/256))
* **public-share:** harden public read-only links — expiry, password, hard-revoke, rate-limit ([#258](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/258))
* **tasks, epics:** blocked-task warning + epic dates / owner / priority / progress ([#259](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/259))


### 🐛 Bug Fixes

* **tracker:** detect keyboard vs mouse via cursor movement; powerMonitor idle activity ([#254](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/254))
* **gantt:** render tasks when the Gantt tab is the reload entry point ([#257](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/257))


## [14.3.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.2.0...v14.3.0) (2026-06-16)


### 🚀 Features

* **platform:** Tier 2 & Tier 3 — outgoing webhooks with delivery log, global search, epics, async CSV/XLSX export jobs, personal API tokens + activity log, pages/wiki, public sharing + intake forms, and the import framework ([#229](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/229))
* **tier1:** comment reactions, recent tasks, auto-archive, burndown chart, and relation alerts ([#228](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/228))
* **auth:** add GitLab OAuth login and harden Google/GitHub sign-in ([#235](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/235))
* **mcp:** server-side permission enforcement and token auth for the AlianHub MCP server ([#238](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/238))
* **stickies:** add personal sticky notes ([#239](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/239))
* **webhooks:** add Slack and Discord delivery format presets ([#243](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/243))
* **demo:** env-gated demo-mode banner ([#244](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/244))
* **dashboard:** dismiss recently-added project suggestions ([#246](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/246))
* **changelog:** show release time in 12-hour format on the What's New page ([#233](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/233))


### 🐛 Bug Fixes

* **exports:** restore staging boot — xlsx was a frontend-only dependency ([#230](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/230))
* **server:** stop the recursive restart wrapper causing spawn EAGAIN outages ([#231](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/231))
* **ui:** consolidate toolbar features into a more-menu and fix Search-All and public share links ([#232](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/232))
* **i18n:** close the Stickies object in en.js so the frontend builds ([#245](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/245))
* scope MCP permission guards to PAT requests and drop the project-count cap ([#248](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/248))
* address safe CodeRabbit findings from the promotion review ([#249](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/249))


### 📘 Documentation

* **readme:** honest feature table, Plane comparison, and services section ([#241](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/241))
* add ROADMAP with a free-stays-free commitment ([#242](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/242))
* add manual test cases for the new features ([#234](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/234))

## [14.2.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.1.0...v14.2.0) (2026-06-10)


### 🚀 Features

* **tasks:** add task-to-task relations between work items — blocks, blocked-by, duplicates, duplicated-by and relates-to, with a Linked Tasks section in task detail, live socket sync, activity history on both sides, and a same-project task search ([07392b0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/07392b078b8a0b9fc6171a1fdcfb1b56fbea46a1), [#221](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/221))


### ⚙️ CI

* **docker:** build only on push to main + release — skip PR triggers ([#218](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/218))
* **lint:** allow long-running branches in promotion PRs ([#217](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/pull/217))

## [14.1.0](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/compare/v14.0.26...v14.1.0) (2026-06-09)


### 🚀 Features

* add CI/CD workflow for deployment and validation ([dfd5b68](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dfd5b68311ba8c44e2f3489e7cf6fafc66423511))
* add comprehensive naming conventions test suite ([0bba15d](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/0bba15d48203cdc1157021d63b32d5822c76908e))


### 🐛 Bug Fixes

* **auth:** prevent reset token reuse, fix logout session error, fix invite link typo ([7fc3ac1](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/7fc3ac1b2fa926bb0f73617cfbd9bb7e4bc02597))
* **email:** use Resend HTTP API to bypass SMTP port blocks on Render free tier ([1fbfabf](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/1fbfabfcb214346ec7545f9ba519029c9ba3d61d))
* **repo-structure:** naming fixes, gitignore updates, env.example ove… ([dd1c3ac](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/dd1c3ac5644bf18914c47dde775f0b7331667753))
* **repo-structure:** naming fixes, gitignore updates, env.example overhaul ([69712b4](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/69712b46136bba6821b7154a32a78c6c25b8c55d))


### 📘 Documentation

* **claude:** add comprehensive development guide for project management system ([5fff69c](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commit/5fff69cf0d1858bf0da8f4c08aa3d023d02c385c))

## [14.0.26] — Initial release-please baseline

The version captured at the moment `release-please` was introduced. No
changes are listed here; everything prior is preserved in the
[git commit log](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/commits/main)
and on the [Releases page](https://github.com/aliansoftwareteam/AlianHub-Project-Management-System/releases).

Going forward, every release will appear above this line with grouped
changes (Features / Bug Fixes / Performance / Refactors / Documentation /
Reverts).
