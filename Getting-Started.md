## Requirements
To start developing you need the following tools and technologies:

```
- Visual Studio 2022
- .NET 8 & C# 12
- Docker Desktop
```

## Repository
To start developing locally, you can clone this repository using the following url:

```
https://github.com/hartmannronnie/NetCV.git
```

## ImageKit
This project uses ImageKit as an external image storage. For the image uploads to work, you need a free ImageKit account and update the `appsettings.Development.json`.

```json
"ImageKit": {
  "BaseUrl": "https://ik.imagekit.io/YOUR_IMAGEKIT_ID",
  "PrivateKey": "YOUR_PRIVATE_KEY"
}
```

**Note:** Never publish your actual private key in the configuration file. For production environments, configure these values using environment variables.

You can find your private key here: https://imagekit.io/dashboard/developer/api-keys

## Docker Container
Afterwards you need to setup the database. Use this command to create a docker container with the mariadb database:

```
docker run --name netcv_mariadb -e MYSQL_ROOT_PASSWORD=netcv$ -e MYSQL_DATABASE=netcv -p 3306:3306 -d mariadb:10.5.23
```

## Migrations
Finally, you can run the migrations using the Package Manager Console. Make sure the selected project is "Infrastructure".

```
Update-Database
```

## Administrator
This web application uses [ASP.NET Core Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-8.0) to authenticate the user. Only one user exists, which is configured in the appsettings. To open the admin panel you can navigate to /Admin and enter the following credentials:

```
Username: admin
Password: netcv$
```

To update the credentials, you can edit the appsettings.json file. If you want to update your password, you need to hash it first. This code might help generating a hash for your password:

```
using System;
using Microsoft.AspNetCore.Identity;

public class Program
{
    public static void Main(string[] args)
    {
        var passwordHasher = new PasswordHasher<IdentityUser>();
        var user = new IdentityUser { UserName = "newUsername" };
        string hashedPassword = passwordHasher.HashPassword(user, "newPassword");

        Console.WriteLine($"Hashed Password: {hashedPassword}");
    }
}
```