**Use [Ruby on Rails](http://rubyonrails.org/)!!! Use [RubyInstaller](http://rubyinstaller.org/) will make more troubles.**

## Problems and Solutions

**Problem**

```
Gem::RemoteFetcher::FetchError: SSL_connect returned=1 errno=0 state=SSLv3 read
server certificate B: certificate verify failed
(https://rubygems.org/gems/RedCloth-4.2.9-x86-mingw32.gem)
An error occurred while installing RedCloth (4.2.9), and Bundler
cannot continue.
Make sure that `gem install RedCloth -v '4.2.9'` succeeds before bundling.
```

**Solution**

```
gem source -r https://rubygems.org/
gem source -a http://rubygems.org/
gem update --system
gem source -r http://rubygems.org/
gem source -a https://rubygems.org/
```

**Problem**

```
Liquid Exception: No repo name found. Specify using PAGES_REPO_NWO environment variables, 'repository' in your configuration, or set up an 'origin' git remote pointing to your github.com repository. in /_layouts/default.html
             ERROR: YOUR SITE COULD NOT BE BUILT:
                    ------------------------------------
                    No repo name found. Specify using PAGES_REPO_NWO environment variables, 'repository' in your configuration, or set up an 'origin' git remote pointing to your github.com repository.
```

**Solution**

Add following line to your _config.yml.

```
repository: <username>/<repo_name>
```

**Problem**

```
SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed
```

**Solution**

1. Download <https://curl.haxx.se/ca/cacert.pem>
2. Add a environment variable SSL_CERT_FILE values `/path/to/cacert.pem`

**Problem**

When install redcarpet with native extension.

```
stdio.h:545: symbols not found __ms_vsnprintf
```

**Solution**

Annotation line 545, add a line `return 0`.

## Reference

* <https://silocean.github.io/2016/10/19/windows-install-jekyll/>