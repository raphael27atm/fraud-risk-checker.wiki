## Pre-requisites
- Git
- Ruby 3.2.0
- Node 20.9.0

## Initial setup 🚀

Clone the repo and install dependencies!

```ruby
$ git clone https://github.com/raphael27atm/fraud-risk-checker && cd fraud-risk-checker && bundle install
```

or use docker :)

### Setup docker

```bash
cd fraud-risk-checker
  sh devops/chmod.sh
  ./devops/environment/setup.sh
  ./devops/docker_compose/config.sh
  ./devops/docker_compose/build.sh
  ./devops/docker_compose/up.sh
  ./devops/docker_compose/exec.sh app bash
    cat /etc/hosts | grep dockerhost
    echo > /dev/tcp/dockerhost/5432 && echo "Postgresql is running"
    echo > /dev/tcp/dockerhost/6379 && echo "Redis is running"
    git status
    exit
  ./devops/docker_compose/down.sh
  exit
```

### Dev

```bash
cd fraud-risk-checker
  ./devops/docker_compose/up.sh
  ./devops/docker_compose/exec.sh app bash
    bundle

    rails db:drop db:create db:migrate db:seed
    rails c
      Redis.new(url: ENV['HOST_REDIS']).keys
      exit

    ./devops/rails/server.sh
    exit
  ./devops/docker_compose/down.sh
  exit
```

### Endpoint

```bash
curl --request POST \
  --url http://localhost:3000/api/v1/fraud/check_transaction \
  --header 'Authorization: Bearer TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
 "transaction_id": 2342357 ,
 "merchant_id": 29744 ,
 "user_id": 97051 ,
 "card_number": "464296******3991" ,
 "transaction_date": "2019-11-31T23:16:32.812632" ,
 "transaction_amount": 373 ,
 "device_id": 285475 
}
'
```


### Response
```bash
{
  "transaction_id": 2342357,
  "recommendation": "deny | approve"
}
```
