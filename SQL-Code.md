## Logins table
    CREATE TABLE logins (
    	userID INT IDENTITY(1,1) PRIMARY KEY ,
    	userLogin VARCHAR(25) NOT NULL,
    	userPassword VARCHAR(25) COLLATE SQL_Latin1_General_CP1_CS_AS NOT NULL,
    	constraint unique_login UNIQUE (userLogin)
    );

## Users table
    CREATE TABLE users (
    	userID INT PRIMARY KEY,
    	firstName NVARCHAR(50),
    	lastName NVARCHAR(50),
    	email VARCHAR(100) NOT NULL,
    	securityQuestion NVARCHAR(255),
    	securityAnswer NVARCHAR(255),
    	constraint unique_email UNIQUE (email),
    	constraint fk_userid foreign key (userID) REFERENCES logins(userID)
    );

## Universities table

[universities.sql](https://github.com/94keegan/LinkedU/blob/master/universities.sql)