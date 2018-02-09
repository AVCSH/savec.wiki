Setting up xdebug in docker can be tricky.

## Port

Default port is changed to `9001`, because default `9000` coliding with php-fpm and can sometimes do nasty things.



## Setting custom loopkback address
### MacOs
Before starting docker-compose stack 
```bash
ifconfig lo0 alias 10.254.254.254
export XDEBUG_REMOTE_HOST=10.254.254.254
```

### Linux
(Not tested, somebody with linux please provide feedback)
1. Setup network interface alias - https://www.cyberciti.biz/faq/linux-creating-or-adding-new-network-alias-to-a-network-card-nic/
2. Set ENV XDEBUG_REMOTE_HOST to alias ip addr `export XDEBUG_REMOTE_HOST=x.x.x.x`

### Windows
If you like to torture yourself, please be so kind, and write here how to do that. 😄 
