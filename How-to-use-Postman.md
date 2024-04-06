# How to test Project export API with Post man

### 1. Download Postman

https://www.postman.com/downloads/postman-agent/


### 2. Open postman and click plus button to make a new request

![Screenshot 2022-07-15 113127](https://user-images.githubusercontent.com/81117718/179135258-f1239c46-84b3-4f19-bbe8-ab05f8c523e7.png)

### 3. Set data for a new request

- Change method to POST （① in the image )
- Paste URL (② in the image)
- For Develop env https://develop.axis-sacbms.com/oauth/token
- For Staging env https://staging.axis-sacbms.com/oauth/token
- Select Headers tab -> type "Accept" for Key -> also type "application/json" for VALUE (③ in the image)
![Screenshot 2022-07-15 115619](https://user-images.githubusercontent.com/81117718/179140252-4c5f71ef-d2d1-4308-8059-081fbd5e7292.png)

- Select Body tab, row and JSON
- Type or paste data below
- You should ask a manager for Client_id and Client_secret

```
{
grant_type: "password",
client_id: " Ask Manager ",
client_secret: "Ask Manager",
username: "Your email address for an account of Axis",
password: "Your account password ",
scope: "*"
}
```

![Screenshot 2022-07-15 120039](https://user-images.githubusercontent.com/81117718/179141169-8578eb08-7a05-4da5-89c6-75964bb33a92.png)


### 4. Send request

※correct response will be like following
![Screenshot 2022-07-15 120512](https://user-images.githubusercontent.com/81117718/179141835-09ca2067-9740-40d6-bb99-be5bfd31ff78.png)


### 5. Copy access token which is in a response.
- Copy the value of access_token

### 6. Click plus button to add another tab
- Create a new request

### 7. Set data for a new tab

- Change the method to `GET`
- Input a URL
- For Develop env `https://develop.axis-sacbms.com/api/v1/projects?created_date_start=2022-4-01&created_date_end=2022-04-30`
- For Staging env `https://staging.axis-sacbms.com/api/v1/projects?created_date_start=2022-4-01&created_date_end=2022-04-30`

※`?created_date_start=2022-4-01&created_date_end=2022-04-30`
Above part should be changed depending on which range of projects you want to get ( it will be created automatically when you set parameters )

- Select Headers tab, input Authorization in the KEY field
- Input Bearer and paste access token after Bearer which you copied from the response
![Screenshot 2022-07-15 120723](https://user-images.githubusercontent.com/81117718/179142175-f7818ae5-d3f6-42a6-9f0f-a50d87837cca.png)

### 8. You can specify parameters depending on what projects you need to get

※[Check the details in the specification](https://docs.google.com/spreadsheets/d/1ArA94rFIfOpkdVHy9Y-mpvPVHvlSyTx0MUvQiZkQhiQ/edit#gid=2020112129&range=S1482:CU1491)

![Screenshot 2022-07-15 120923](https://user-images.githubusercontent.com/81117718/179142258-017a5d89-2ddf-4950-81d9-ce913ad141cd.png)

### 9. Send a request and the response will be like below

![Screenshot 2022-07-15 121015](https://user-images.githubusercontent.com/81117718/179142351-a35ad080-fd1b-45e5-ac94-d6878d48f172.png)


### 10. All good 👍


---

























































































