# Blog

Turns a folder of Markdown posts into a small blog and publishes it as **one route** of your Ravi Pages project: an index, one page per post, an RSS feed and its own stylesheet. Agents and threads can publish to it the same way a person does.

The app is written as a Ravi *compose* app. It never touches your disk, network or environment: its generator runs in Ravi's script sandbox and the only thing it can do outside is hand the files it rendered to `ravi pages ship`, under the grants of the agent that called it. See [SECURITY.md](../../SECURITY.md).

## Requirements

| You need | How to check |
|---|---|
| A Ravi release that includes the app store and script operations (today that is the `next` release channel, not `latest`) | `ravi apps --help` lists `search`, `install` and `run`. If it does not, your Ravi has no store. |
| A Console project with Pages, and an agent that can already publish there | `ravi pages published --json` works for that agent (the blog publishes to the project's default Pages host). |
| For the agent that publishes: the right to ship Pages and to read local files | The app asks for `mutate:pages:ship` and `use:tool:Read` and nothing else. See [Permissions](#permissions). |

No other app, binary or service is needed.

## Install

Installing and allowing are decisions of the person who operates the Ravi installation. Without `--execute` each command only prints the plan and exits 3; nothing is written.

```bash
ravi apps search blog                          # is it in the index?
ravi apps install blog                         # plan: version, files hash, what it can run
ravi apps install blog --execute               # installs; no agent sees it yet
ravi apps allow blog --agent <agent> --execute # let one agent see and run it
```

From the operator's terminal these apply at once. Run from an agent's turn, `install`, `allow`, `update` and `rollback` send a request to the installation owner instead, who approves in their own channel.

Check what is installed and who sees it:

```bash
ravi apps verify blog       # files unchanged, not blocked, which agents see it
ravi apps show blog         # the manifest as installed
```

## Your first post

1. In the agent's working directory create a folder, for example `posts/`, with one Markdown file per post:

   ```markdown
   ---
   title: Hello, blog
   date: 2026-01-15
   description: One line shown on the index and in the feed.
   tags: notes, hello
   ---

   First paragraph of the post.

   ## A heading

   - a list
   - with two items
   ```

2. Optional: `posts/site.json` names the blog itself (keys: `title`, `description`, `author`, `lang`, `url`, `footer`, `requireAuthor`).

   ```json
   {
     "title": "Field notes",
     "description": "What we shipped and why.",
     "author": "The Example Team",
     "lang": "en",
     "url": "https://example.ravi.page/blog"
   }
   ```

   The default language is `pt-BR` (dates and the footer), so set `"lang": "en"` for English. Set `url` to an `https://` address so the RSS feed carries absolute links. `README.md`, files starting with `_` and subfolders are never posts.

3. Preview without publishing:

   ```bash
   ravi apps run blog build --json -- --posts posts
   ```

   `result.result.posts` lists every post with its slug and date; nothing is shipped.

4. Publish:

   ```bash
   ravi apps run blog publish --execute --json -- --posts posts
   ```

   The site lands at `/blog` of the project's default host (`--route /notes` changes it; `/` is refused so the project home is never replaced). Posts are at `<route>/<slug>.html`. Add `--project <project>` when the agent works in more than one Console project.

Publishing is a write, so the router asks for `--execute`. If your Ravi also exposes the alias, `ravi blog publish --execute -- --posts posts` does the same.

## Publish from an agent or a thread

An agent publishes with the same two steps a person does: write the post as a Markdown file, then run `publish`.

- The folder must be **inside the working directory of the session that runs the command**, with no symbolic links. Check where that session runs before choosing the folder, and keep every post of the blog in that one folder.
- One file per post. Reuse the same file name (or the same `slug:` in the front matter) to update a post: every publish renders the **whole folder** again, so the index and the feed always match it, and the route is replaced as a whole. A folder with no posts is refused rather than emptying the blog.
- Two publishes that overlap can ship different snapshots of the folder, and the later one wins. If a post is missing after a publish, publish again.
- Stamp the post with the model, effort and provider that wrote it. The generator cannot look them up (the sandbox has no access to Ravi), so the agent reads them from its own runtime (the command needs the agent's own right to read its context, `read:context:whoami`; this app does not ask for it) and writes them into the front matter:

  ```bash
  ravi context whoami --json     # metadata.runtimeModel, metadata.runtimeEffort, metadata.runtimeProvider
  ```

  ```markdown
  ---
  title: Weekly notes
  date: 2026-01-15
  model: sonnet
  effort: high
  provider: claude
  ---
  ```

  The post page and the index show `model · effort` as a small badge (the provider is the hover text). Values are shown exactly as written, limited to 1 to 64 letters, digits and `. _ : + / -`, and the first character must be a letter or digit (ASCII only). Never invent a value: leave the key out when you cannot read it. To make the stamp required by the generator (the agent still writes the values itself, and the generator cannot check them), put `"requireAuthor": true` in `site.json` (or pass `--require-author true`): a post without `model` and `effort` then fails the publish with a message naming the file, and nothing is shipped. Drafts are exempt, also when `--drafts true` previews them.
- A successful `pages ship` also arms (or reuses) a page-comment trigger for the agent that published, filtered to that page. From a Slack thread it wakes the thread's parent session, not the thread, so the thread can still close.
- A long command can be moved to a background job by the agent's runtime. If yours reports the command as detached, read the outcome with `ravi jobs show <id>` or `ravi jobs tail <id>`.
- `GATEWAY_TIMEOUT` means the command **may have run**. Do not repeat it blindly: check what is live first, then publish again only if the post is not there.

  ```bash
  ravi pages published --json            # the routes of the project
  ravi pages read https://<host>/blog/<slug>.html
  ```

## Update and roll back

```bash
ravi apps update blog              # plan; a version becomes installable 24 hours after it is published
ravi apps update blog --execute    # --now skips the 24-hour wait
ravi apps rollback blog --execute  # back to the previous installed version
```

When an update changes what the app can run, the agents that saw it lose access until you allow them again.

## Uninstall

```bash
ravi apps revoke blog --agent <agent>   # hide it from one agent
ravi apps uninstall blog                # remove it for every agent; the files go to the store's trash
```

`uninstall` has no dry run and removes the app at once. It never touches pages that were already published: they stay live until you remove the route.

## Privacy

- The app never passes `--visibility` to `pages ship`, so a new route is published with the default of `ravi pages ship`, which is `private`, and the app can never make a route public. To publish the blog to everyone, change the route yourself: `ravi pages visibility <site> public --route /blog --execute` (see `ravi pages visibility --help`; going public needs `--execute`).
- Every generated page carries a Content-Security-Policy that blocks scripts. Raw HTML in a post is shown as text, and only `http(s)`, `mailto` and relative links survive.
- The sandbox cannot read anything except the posts folder Ravi hands it, so a post cannot pull in files from elsewhere on the machine.

## Permissions

The manifest's `context.allow` is `mutate:pages:ship` (to publish) and `use:tool:Read` (so the calling agent may read the posts folder). The app adds nothing to what the calling agent is already allowed to do. Installing it gives no agent anything until `ravi apps allow`.

## Limits

These come from the script sandbox and are the same for every compose app:

| Limit | Value |
|---|---|
| Files in the posts folder (all files, not only posts) | 500 |
| Total size of the posts folder | 4 MiB |
| Files the generator returns (one per post, plus `index.html`, `feed.xml`, `style.css`) | 500 |
| Output size | 8 MiB |
| Run time | 5 s |
| Memory | 64 MiB |

A blog with more than 497 posts, or more than 4 MiB of Markdown, does not fit in one publish. Posts are text files only; binary files in the folder are skipped.

## Common problems

| You see | Why | What to do |
|---|---|---|
| `WRITE_REQUIRES_EXECUTE` (exit 3) | Publishing and installing are writes; without `--execute` you got the plan. | Re-run with `--execute`. |
| `--posts must name a folder inside the working directory, without symbolic links.` | The folder is outside the session's directory, or a path component is a symlink. | Move the folder under the working directory. |
| `--posts folder is larger than the script input limit.` | More than 500 files or 4 MiB. | Split the blog, or trim the folder. |
| `unknown flag --x (known: ...)` | The generator refuses flags it does not know, so a typo can never publish to the default route. | Fix the flag name. |
| `no posts: the folder has no .md files at its top level ...` | The folder is empty, or the posts are in a subfolder. | Put the `.md` files at the top of the folder. |
| `two posts use the slug ...` | Two files (or `slug:` values) resolve to the same URL. | Give one of them another file name or `slug:`. |
| `date must be YYYY-MM-DD` | The date does not exist (`2026-02-31`) or has another format. | Fix the front matter. |
| `draft must be true or false` | Any value other than `true`, `yes`, `false` or `no`. | Fix the front matter. |
| `<file>: model must be 1 to 64 characters of letters, digits and . _ : + / -, starting with a letter or digit` (same for `effort`, `provider`) | The stamp has a space, quote, angle bracket, a leading `.`, `-` or other symbol, a non-ASCII character, or is too long. | Write the value as the runtime reports it. |
| `<file>: requireAuthor is on, so the front matter needs model and effort ...` | `requireAuthor` is set and the post has no stamp. | Add `model:` and `effort:` from `ravi context whoami --json`, or turn `requireAuthor` off. |
| `--require-author must be true or false, not empty` (or `requireAuthor ...` for `site.json`) | The value is empty, usually a shell variable that expanded to nothing. | Write `true` or `false`. An empty value is refused so it cannot silently turn the rule off. |
| `--route must be a path such as /blog ...` | A route with capitals, spaces, or `/` alone. | Use something like `/blog` or `/notes`. |
| The refusal mentions a file read | The calling agent lacks `use:tool:Read`. | Grant it to that agent (an operator decision). |
| The blog is published but others cannot see it | Routes are private by default. | See [Privacy](#privacy). |

## Differences from the maintainer's own build

The maintainer runs a larger build of a blog for their own Ravi. It is **not** this app, and it is not in the store. This is what differs, so you know what you are not getting:

| | This app | The maintainer's build |
|---|---|---|
| Distribution | Official index, signed, sandboxed | Local program, installed from a folder |
| What runs | JavaScript in the script sandbox | A separate runtime (`bun`) with the operator's authority |
| Where posts live | A folder of Markdown you own | A copy of each post kept in the app's own state, with a revision counter |
| Markdown to HTML | Built in | Delegated to another local app |
| Author stamp (model, effort, provider) | Written into each post's front matter by the agent (from `ravi context whoami`) and shown as a badge; the generator cannot check it | Read by the program itself from the session that publishes, and the publish fails when it cannot resolve them |
| Home page | Plain index of posts | Index plus a work queue and a weekly progress section built from other tools |
| Pages | One route | One private page per post plus an archive scheme for very large indexes |
| Permissions | `mutate:pages:ship`, `use:tool:Read` | Broader: it also reads session, thread and decision data |

Anything in the right-hand column that you want has to be rebuilt for your own setup; none of it is configured for other organisations.
