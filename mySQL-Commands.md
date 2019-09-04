use database;

create database/table;

show database/table

describe table;

insert into TABLE (fält) values (värden);

select field(*) from table;

create table test (id int unsigned auto_increment, primary key (id)) engine = innodb;

alter table test add body varchar(255) not null;

show tables;

create database tweet;

delete database tweet;

create table tweet;

 alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;

alter table tweet add author varchar(100) not null;

 insert into tweet (body, created_at, updated_at, author) values ("Hello world", now(), now(), "ad");
