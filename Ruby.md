## NEW

Mint now includes ruby 2.3 by default. You only need to:

```bash
sudo apt-get install -y ruby2.3-dev
sudo gem instal middleman -v 3.2.0
```

## OLD

This will install ruby `2.2`. I'd recommend running each line one at a time.

```bash
sudo apt-get install -y software-properties-common
sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update

sudo apt-get install -y ruby2.2 ruby2.2-dev ruby-switch
sudo ruby-switch --set ruby2.2
ruby -v
sudo gem install bundler
```

Note that use of `bundler` will this will create `~/.bundle` and `~/.gem`.