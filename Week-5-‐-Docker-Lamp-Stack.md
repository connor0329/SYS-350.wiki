# Lab

## Get the Lamp-stack.zip file on your server

The `lamp-stack.zip` file includes the starter files needed for the lamp stack. This consists of a `/db` folder with the database setup script (`init.sql`) and a `php` folder containing the Docker file and the webpage code (`index.php`)

>!NOTE
> https://champlain.instructure.com/courses/2682758/files/410557267/download?download_frd=1

```bash
scp scp lamp-stack.zip connor@<server-ip>:
ssh connor@<server-ip>
unzip lamp-stack.zip
mv lamp-stack lamp-stack-terraform
ls -R
```

<img width="372" height="198" alt="image" src="https://github.com/user-attachments/assets/a8d9d44a-d3a2-4ed4-8e5f-92b796d2e06b" />

```bash
lamp-stack/
├── docker-compose.yml
├── db/
│   └── init.sql
└── php/
    ├── Dockerfile
    └── src/
        └── index.php
```

