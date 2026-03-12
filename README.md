# FSD.
#mysqlDB

CREATE DATABASE assignment_system;

USE assignment_system;

CREATE TABLE users(
id INT AUTO_INCREMENT PRIMARY KEY,
username VARCHAR(50),
password VARCHAR(50),
role VARCHAR(20)
);

CREATE TABLE assignments(
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(100),
course VARCHAR(100),
due_date DATE,
description TEXT
);

INSERT INTO users VALUES
(1,'student1','123','student'),
(2,'faculty1','123','faculty');

INSERT INTO assignments(title,course,due_date,description)
VALUES
('Web Dev','FSD','2026-03-20','Build web app');
