Feel free to edit this.  
CREATE TABLE Users (  
	UserID IDENTITY(1,1) PRIMARY KEY,  
	UserType VARCHAR(10) NOT NULL,  
	UserName VARCHAR(255) UNIQUE NOT NULL,  
	Password VARCHAR(255) NOT NULL,  
	Email VARCHAR(255) NOT NULL,  
);
