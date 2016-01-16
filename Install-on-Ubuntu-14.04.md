# RVM

```
sudo apt-get update
sudo apt-get install curl
```
``
Or
`curl -sSL https://rvm.io/mpapis.asc | sudo gpg --import -`

```
curl -L https://get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
rvm requirements
apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config
apt-get install libgmp-dev
```
# Ruby
```
rvm install ruby-2.3.0
gem install rails
gem install bundler
```

## MongoDB