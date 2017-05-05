# **Verkáætlun**

## Efnisöflun
Við tókum Hip-Hop, Rock, POP, Electro og Indie lagtegundir.

Útgefendurnir eru: Sumerian Regords, Red Hill og Interscope

Hverjir við tókum:

### Eminem - Solo artist

albúm:

Recovery

Encore

Lög:

Not Afraid

Love The Way You Lie

Ass Like That

Just Lose It

### System of a Down - Hljómsveit

albúm:

Mezmerize

Toxicity

lög:

Violent Pornography

Cigaro

Chop Suey!

Arials

### Katy Perry - Solo Artist

Prism

lög:

Love me

Double Rainbow

### Skrillex - DJ

Scary Monsters and Nice Sprites

lög:

Rock and Roll

All I Ask Of You

### of Monsters and Men - Hljómsveit

My Head is an Animal

lög:

The King and The Lionheart

Little Talks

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

insert into Tegund(Nafn)

VALUES('Hiphop'),

('Rock'),

('Pop'),

('Electro'),

('Indie');


insert into Flokkur(Nafn)

VALUES('Hljómsveit'),

('DJ'),

('Solo Artist');


insert into Útgefandi(Nafn)

VALUES('Sumerian Records'),

('Red Hill'),

('Interscope');


insert into Flytjandi(Nafn,stofndagur,Starfslok,Flokkur_Flytjanda)

VALUES('Eminem',1996,NULL,'Solo Artist'),

('System Of A Down',1994,NULL,'Hljómsveit'),

('Katy Perry',2001,NULL,'Solo Artist'),

('Skrillex',2004,NULL,'DJ'),

('Of Monsters And Men',2010,NULL,'Hljómsveit');


insert into Diskur(Nafn,Útgáfuár,Disk_Tegund,Flytjandi_disks,Útgefandi_disks)

VALUES('Toxicity',2001,'Rock','System Of A Down','Sumerian Records'),

('Prism',2013,'Pop','Katy Perry','Sumerian Records'),

('Scary Monsters And Nice Sprites',2013,'Electro','Skrillex','Red Hill'),

('My Head Is An Animal',2011,'Indie','Of Monsters And Men','Red Hill'),

('Recovery',2010,'Hiphop','Eminem','Interscope'),

('Encore',2004,'Hiphop','Eminem','Interscope'),

('Mezmerize',2005,'Rock','System Of A Down','Sumerian Records');


insert into Lag(Nafn,Lengd, Diskur)

VALUES('Little Talks',4.26,'My Head Is An Animal'),

('The King And The Lionheart',4.32,'My Head Is An Animal'),

('Chop Suey!',3.30,'Toxicity'),

('Arials',6.11,'Toxicity'),

('Not Afraid',4.10,'Recovery'),

('Love The Way You Lie',4.15,'Recovery'),
