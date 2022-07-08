# Welcome to the Todoser wiki!

Вместо слов приветствия [для новых разработчиков:](https://github.com/vovs03/Todoser/wiki/For-new-contributors)

> [Code review | :octocat: Github](https://github.com/vovs03/Todoser/wiki/F.A.Q./#workflow--github) | [**Wiki GIT**](https://github.com/vovs03/Todoser/wiki/Git)

 [ [DB](https://github.com/vovs03/Todoser/wiki/DB) | [Docker](https://github.com/vovs03/Todoser/wiki/Docker) | [Errors](https://github.com/vovs03/Todoser/wiki/Errors) | [🐙 Git commands](https://github.com/vovs03/Todoser/wiki/Git)]

## Todoser start locally

- [🏗 Placement](https://github.com/vovs03/Todoser/wiki/Placement%5Bhome,-ubuntu%5D)

> попробуй запустить yarn add popper.js@^1.16.1
> ну и потом bin/webpack-dev-server
> останови проект -> удали папку node_modules -> rails webpacker:install -> yarn install -> bundle install -> rails server

- `yarn install` 
- `bundle install`
- `rails server`

---

## MacOs 10.15
<img width="600" alt="Снимок экрана 2022-07-08 в 13 11 45" src="https://user-images.githubusercontent.com/21124057/177973018-45e0bd55-7bc5-49b4-ad8a-66aa71e8da60.png">

### Gem - `pg`

```terminal
➜  Todoser git:(master) ✗ /bin/zsh --login
➜  Todoser git:(master) ✗ rvm use 2.7.0@rails614
Using /Users/vovs03/.rvm/gems/ruby-2.7.0 with gemset rails614
➜  Todoser git:(master) ✗ gem install pg        
Fetching pg-1.4.1.gem
Building native extensions. This could take a while...
ERROR:  Error installing pg:
	ERROR: Failed to build gem native extension.

    current directory: /Users/vovs03/.rvm/gems/ruby-2.7.0@rails614/gems/pg-1.4.1/ext
/Users/vovs03/.rvm/rubies/ruby-2.7.0/bin/ruby -I /Users/vovs03/.rvm/rubies/ruby-2.7.0/lib/ruby/2.7.0 -r ./siteconf20220708-76454-ckvodc.rb extconf.rb
Calling libpq with GVL unlocked
checking for pg_config... no
checking for libpq per pkg-config... no
Using libpq from 
checking for libpq-fe.h... no
Can't find the 'libpq-fe.h header
*****************************************************************************

Unable to find PostgreSQL client library.

Please install libpq or postgresql client package like so:
  brew install libpq

or try again with:
  gem install pg -- --with-pg-config=/path/to/pg_config

or set library paths manually with:
  gem install pg -- --with-pg-include=/path/to/libpq-fe.h/ --with-pg-lib=/path/to/libpq.so/

*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
	--with-opt-dir
	--with-opt-include
	--without-opt-include=${opt-dir}/include
	--with-opt-lib
	--without-opt-lib=${opt-dir}/lib
	--with-make-prog
	--without-make-prog
	--srcdir=.
	--curdir
	--ruby=/Users/vovs03/.rvm/rubies/ruby-2.7.0/bin/$(RUBY_BASE_NAME)
	--with-pg
	--without-pg
	--enable-gvl-unlock
	--disable-gvl-unlock
	--enable-windows-cross
	--disable-windows-cross
	--with-pg-config
	--without-pg-config
	--with-pg_config
	--without-pg_config
	--with-libpq-config
	--without-libpq-config
	--with-pkg-config
	--without-pkg-config
	--with-pg-dir
	--without-pg-dir
	--with-pg-include
	--without-pg-include=${pg-dir}/include
	--with-pg-lib
	--without-pg-lib=${pg-dir}/lib

To see why this extension failed to compile, please check the mkmf.log which can be found here:

  /Users/vovs03/.rvm/gems/ruby-2.7.0@rails614/extensions/x86_64-darwin-19/2.7.0/pg-1.4.1/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in /Users/vovs03/.rvm/gems/ruby-2.7.0@rails614/gems/pg-1.4.1 for inspection.
Results logged to /Users/vovs03/.rvm/gems/ruby-2.7.0@rails614/extensions/x86_64-darwin-19/2.7.0/pg-1.4.1/gem_make.out
➜  Todoser git:(master) ✗ 
```

- `brew install libpq`

⚠️ 
```terminal
==> libpq
libpq is keg-only, which means it was not symlinked into /usr/local,
because conflicts with postgres formula.

If you need to have libpq first in your PATH, run:
  echo 'export PATH="/usr/local/opt/libpq/bin:$PATH"' >> ~/.zshrc

For compilers to find libpq you may need to set:
  export LDFLAGS="-L/usr/local/opt/libpq/lib"
  export CPPFLAGS="-I/usr/local/opt/libpq/include"

For pkg-config to find libpq you may need to set:
  export PKG_CONFIG_PATH="/usr/local/opt/libpq/lib/pkgconfig"
```

- [x] 👍🏻 `gem install pg`