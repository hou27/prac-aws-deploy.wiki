```bash
docker run -it --name pracawsdeploy hou27/pracawsdeploy
```

```bash
docker commit -a "hou27" -m "Update env file" pracawsdeploy hou27/pracawsdeploy:0.1.2
```

```bash
docker push hou27/pracawsdeploy
```