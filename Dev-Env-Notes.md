# git remote add upstream
git remote add upstream https://github.com/mlibrary/umrdr.git

# Need only do once
cd ~/umrdr/config
cp database.yml.sample database.yml
cp ezid.yml.sample ezid.yml
cp mcommunity.yml.sample mcommunity.yml
cp redis.yml.sample redis.yml
cp secrets.yml.sample secrets.yml
cp blacklight.yml.sample blacklight.yml
cp solr.yml.sample solr.yml

bundle update solr_wrapper

cd ~/umrdr; bundle exec rake db:migrate

# Running locally
run in separate tabs:

bundle exec solr_wrapper -d solr/config/ --collection_name hydra-development
alias fedorago='bundle exec fcrepo_wrapper -p 8984'
alias fedoragorspec='bundle exec fcrepo_wrapper -p 8986'
alias redisgo='redis-server'
alias railsgo='bundle exec rails s'
alias solrgorspec='bundle exec solr_wrapper -p 8985 -d solr/config/ --collection_name hydra-test'

# Running tests