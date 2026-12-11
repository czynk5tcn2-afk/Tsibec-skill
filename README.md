# AI Skill Cheat Sheet

A searchable, static reference for AI skills, built for the *Behind the Screen* showcase. Look up a situation, find a command or prompt, and browse examples for software engineering, writing, research, and automation. The page follows your system's light or dark appearance.

![AI Skill Cheat Sheet: situations mapped to commands, with searchable skill cards](docs/screenshot.png)

中文：给 AI 写 skill 的速查卡。按场景搜命令和提示词，一键复制，不用装任何东西。

## Run locally

Run these commands from the directory containing this README. With Python 3 installed, serve the site and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

The page needs no build step. Search runs in the browser. The copy button works on localhost and HTTPS in browsers that allow clipboard access. Fraunces and JetBrains Mono load from Google Fonts, with local font fallbacks.

## Customize

- Edit the `router` array in `site/index.html` to change the situations and their suggested commands or prompts.
- Edit `groups` to change the cards. Each card has a name, a manual flag, a description, and a use case. Set the flag to `true` for a slash command or `false` for a plain-language prompt. Use command names from your own setup.
- Edit the archived skill example in the HTML. It assumes active skills live in `~/.claude/skills/` and inactive skills live in `~/.claude/skills-off/`.
- Set colors and fonts in the `:root` CSS variables.

In a source checkout that includes the release guard, run `node tools/check-public.mjs` from the repository root before sharing this directory.

## Deploy to Cloudflare Workers

With a Cloudflare account and Node.js with npm installed, run these commands from the directory containing this README.

```sh
cp wrangler.jsonc.example wrangler.jsonc
npx wrangler login
npx wrangler dev --config wrangler.jsonc
```

Set `name` in `wrangler.jsonc` to the Worker you want to create or update. Stop the local preview, then deploy and open the URL Wrangler prints.

```sh
npx wrangler deploy --config wrangler.jsonc
```

Workers Static Assets serves the contents of `site/` directly. [Cloudflare Workers Static Assets guide](https://developers.cloudflare.com/workers/static-assets/get-started/)

## License

[MIT](LICENSE)
