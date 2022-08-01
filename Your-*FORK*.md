# Работа с форком

## Q: Проверить подключенные удалённые репозитории

> :a: `git remote -v`

```terminal
origin	git@github.com:vovs03/Todoser.git (fetch)
origin	git@github.com:vovs03/Todoser.git (push)
upstream	git@github.com:XaoGao/Todoser.git (fetch)
upstream	git@github.com:XaoGao/Todoser.git (push)
```

## Q: Ошибки `webpacker` после первого применения миграций

Webpacker::Manifest::MissingEntryError at /
Webpacker can't find `application.js` in `/Users/vovs03/GitHub/Todoser/public/packs/manifest.json`. Possible causes:
1. You want to set `webpacker.yml` value of compile to true for your environment
   unless you are using the `webpack -w` or the webpack-dev-server.
2. webpack has not yet re-run to reflect updates.
3. You have misconfigured Webpacker's `config/webpacker.yml` file.

- `rails webpacker:install`
- `rails s`