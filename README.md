# Local serve

## One-time setup (Ubuntu)

```bash
sudo apt update && sudo apt install ruby-full
```

Why: Jekyll and Bundler are Ruby tools, so Ruby must exist first. [web:65]

```bash
gem install bundler --user-install
```

Why: this installs `bundle` for your user, which avoids needing a system-wide install. [web:61][web:64]

```bash
echo 'export PATH="$(ruby -r rubygems -e '\''puts Gem.user_dir'\'')/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Why: user-installed gem executables are often not on `PATH`, so `bundle` may exist but not be runnable. [web:57][web:62]

## Per-repo setup

```bash
bundle config set --local path vendor/bundle
bundle install
```

Why: this keeps gems inside the repo and avoids the `/var/lib/gems/...` permission problem. [web:80][web:84]

## Run

```bash
bundle exec jekyll serve --livereload
```

Why: `bundle exec` uses the repo’s installed gems, and `--livereload` refreshes the browser while editing. [web:51][web:16][web:23]

Open <http://localhost:4000>. Why: that is the default local Jekyll preview URL. [web:16][web:23]