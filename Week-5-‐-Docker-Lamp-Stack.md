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

```


