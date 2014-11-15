### 1 Fork and clone the repository.

### 2 Make sure you have Ruby 2.0.0-p247 installed
I recommend using chruby to change your rubies if you don't already have rvm or rbenv set up. A good setup guide is available here: http://zaiste.net/2013/04/towards_simplicity_from_rbenv_to_chruby/

### 3 PostgreSQL 

#### OS X
It's recommended to install Postgres with [homebrew](http://brew.sh/) 
You might find some problems with Postgres after upgrading to Yosemite. 
I had a lot of problems with permissions and such. 
  * $ brew install postgresql
  * $ initdb /usr/local/var/postgres
  * $ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

#### Debian
The `postgresql-contrib` package is required to install the Unaccent extension.

#### Phantom.js
This is needed for the Cucumber Tests.
This can be achieved by a simple `brew install phantomjs` 

### 4 Bundle Install
In the repository directory run <code>bundle install</code> to install all dependencies.

### 5 Set up local DB
Make sure Postgres is running, then run <code>rake db:setup</code>. This will create the development database, set it up for the application and fill it with some of the original safe2pee data (about 30 restrooms in SF), which you can use during development.

### 6 Set up Pow
Install Pow using : <code>   $ curl get.pow.cx | sh </code>
Set up Refuge for use with Pow:
  * $ cd ~/.pow
  * $ ln -s /path/to/refugerestrooms
  * $ open http://refugerestrooms.dev/

### 7 Optional tasks:
run <code>rake db:fix_accents</code> to clean up encoding problems in the safe2pee data. (Use <code>rake db:fix_accents[dry_run]</code> to preview the changes.)