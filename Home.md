The code refers to a "users" and a "logins" table. This is the code I used for assignment 4. Thoughts?

    CREATE TABLE logins (
    	userID INT IDENTITY(1,1) PRIMARY KEY ,
    	userLogin VARCHAR(25) NOT NULL,
    	userPassword VARCHAR(25) COLLATE SQL_Latin1_General_CP1_CS_AS NOT NULL,
    	constraint unique_login UNIQUE (userLogin)
    )

    CREATE TABLE users (
    	userID INT PRIMARY KEY,
    	firstName NVARCHAR(50) NOT NULL,
    	lastName NVARCHAR(50) NOT NULL,
    	email VARCHAR(100) NOT NULL,
    	securityQuestion NVARCHAR(255) NOT NULL,
    	securityAnswer NVARCHAR(255) NOT NULL,
    	constraint unique_email UNIQUE (email),
    	constraint fk_userid foreign key (userID) REFERENCES logins(userID)
    )

