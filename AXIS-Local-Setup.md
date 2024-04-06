### Cloning Repository

```sh
git clone https://github.com/sacdev/eos.git
```

### Open AXIS in VS Code
```sh
cd eos
code .
```

### Run Docker Containers
_(Assuming AXIS already opened in VS Code)_
```
cd eos_ld
docker-compose up -d --build
```
_Note: pulling docker images will take time for the first time_

### Workspace
This is where all Laravel related commands will be executed.

To enter `workspace`, run the following command

```
cd eos_ld
docker-compose exec workspace bash
```


***


_(Assuming already entered in `workspace`)_

![image](https://user-images.githubusercontent.com/36871215/159422564-78a2e29d-546e-45fa-95e0-4ef9826be083.png)

_Execute the following commands:_


### Install Composer Packages
```
composer install
```


### Install NPM Packages
```
npm install
```

### Migrate Database
```
php artisan migrate
```

### Populate DB with default data (SEED)
```
php artisan db:seed
```

### Build files
```
npm run watch-poll
```

### Visit AXIS in the browser
[http://eos_web.localhost](http://eos_web.localhost)

### Default Admin Account
```
email: sac_dev_eos_manage+admin@septeni-adcreative.co.jp
password: 40~Rjrt9nMZKl*qNLV^
*old pw: |9UQANkx#g7Y
```

### Workbench
![image](https://user-images.githubusercontent.com/36871215/159428589-3eed23cf-cb75-4924-845a-79dd321e2cc4.png)



# NEXT
https://github.com/sacdev/eos/wiki/Pusher-Setup





















































