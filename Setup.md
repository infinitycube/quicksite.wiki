## Setup Project

You can setup your Slim 4 project with QuickSite in a line of command in terminal / command-prompt.

```bash
$ composer create-project infinitycube/quicksite myproject
```

Go to your project directory

```bash
$ cd myproject
```

If you are have Docker installed and running, you may start your development server immediately by running.

```bash
$ docker-compose up
```

By running `docker-composer up` you can access 3 containers.

1. Local Host at `http://localhost:8080/`
2. PhpMyAdmin at `http://localhost:9191` (user name : `user` and password : `secret`)
3. MySQL Server container (default name `dbserver`, you may SSH in to use mysql commands)

**No Docker**

For those who don't have Docker, you must create a database and assign user access in your local mysql server. Then you need to edit the file
`./app/settings.php` look for `db` and give values to `host` `dbname` `port` `user` and `password`

Now you can start local server

```bash
$ composer start
```

Point your browser to `http://localhost:8080/` to view the site.

### Example Todo App

To make the example todo app working you need to run the migration bundled with this scaffolding.

For those who use Docker, you need to SSH into your docker container while it is running.

```bash
$ docker exec -it quick_site bash
```

Those who don't use Docker can skip the above step.

Now run the bundled migration.

```bash
$ php vendor/bin/doctrine-migrations migrations:migrate
```

You may now view the Todo app by pointing your browser to `http://localhost:8080/todo/`
