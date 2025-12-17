# Flask Backend API Google Login


<p align="justify">
This project implements Google authentication using exclusively the backend. The solution is developed with Flask as an API, fully handling the registration, authorization, and login processes through Google, without any frontend involvement in the authentication logic.
</p>

<p align="center">
  <img src="README-images/dashboard.png" alt="Step1">
</p>


<p align="center">
  <img src="README-images/home.png" alt="Step2">
</p>




------


## Steps to implement it
Backend Options for do it: 


1. Use virtual enviroments and apply  requirements.txt 
   
```python
conda create -n environment_name python=3.10
```

```python
pip install -r requirements.txt
# for save list of packages
# pip freeze > requirements.txt
```

2. Create .env

```python
GOOGLE_CLIENT_ID=your_google_client_id_here
GOOGLE_CLIENT_SECRET=your_google_client_secret_here

SECRET_KEY=your_secret_key_here
#if only use sqlite
DATABASE_URL=sqlite:///users.db

```
3. Create Google Console Project and enable Google+ API

<p align="center">
  <img src="README-images/googleConsole.png" alt="Step3">
</p>

<p align="center">
  <img src="README-images/enableGoogleplus.png" alt="Step4">
</p>

4. if only use docker for db mysql or postgresql

Use Docker 
```python
#Comands for use docker container mysql
docker run --name mymysql -e MYSQL_ROOT_PASSWORD=mypassword -p 3306:3306 -d mysql:latest

docker exec -it mymysql bash

#Inside of the container mysql
mysql -u root -p

create database flaskmysql;

```
And your .env in DATABASE_URL wiil be 

```python
# posgresql example

DATABASE_URL= postgresql://postgres:mypassword@localhost:5432/flaskpostgresql

# mysql example
DATABASE_URL=mysql+pymysql://root:mypassword@localhost:3306/flaskmysql

```



-----

Credits to : [youtube link](https://www.youtube.com/watch?v=wctDfjx4xIw)

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author / Autor

**Diego Ivan Perea Montealegre**

- GitHub: [@diegoperea20](https://github.com/diegoperea20)

---

Created by [Diego Ivan Perea Montealegre](https://github.com/diegoperea20)