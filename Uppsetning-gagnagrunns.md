# **Verkáætlun**

## Efnisöflun


## Uppsetning 
CREATE DATABASE 1310932179_Lokaverkefni

CREATE TABLE Tegund
(
ID int AUTO_INCREMENT,

Nafn VARCHAR(255) PRIMARY KEY not null,

key (id)

);

CREATE TABLE Flokkur
(
ID int AUTO_INCREMENT,

Nafn VARCHAR(255) PRIMARY KEY not null,

key (id)

);

CREATE TABLE Útgefandi

(

ID int AUTO_INCREMENT,

Nafn VARCHAR(255) PRIMARY KEY not null,

key (id)

);

CREATE TABLE Flytjandi

(

ID int AUTO_INCREMENT,

Nafn VARCHAR(255) PRIMARY KEY not null,

stofndagur int,

Starfslok int,

Flokkur_Flytjanda VARCHAR(255) NOT NULL,

FOREIGN KEY (Flokkur_Flytjanda) REFERENCES flokkur (Nafn),

key(id)

);

CREATE TABLE Diskur

(

ID int AUTO_INCREMENT not null,

Nafn VARCHAR(255) PRIMARY KEY,

Útgáfuár int(4),

Disk_Tegund varchar(255) ,

Flytjandi_disks VARCHAR(255) not null,

Útgefandi_disks VARCHAR(255) not null,

FOREIGN KEY (Flytjandi_disks) REFERENCES Flytjandi(Nafn),

FOREIGN KEY (Útgefandi_disks) REFERENCES Útgefandi(Nafn),

FOREIGN KEY (Disk_Tegund) REFERENCES Tegund(Nafn),

key(id)

);

CREATE TABLE Lag

(

ID int AUTO_INCREMENT,

Nafn VARCHAR(255),

Lengd CHAR(5),

Diskur VARCHAR(255),

FOREIGN KEY (Diskur) REFERENCES Diskur(Nafn)

);
