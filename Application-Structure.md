**public/**
All front-end code goes into the "public" folder. This helps to emphasize that anything in this folder will be available to the world - and thus sensitive information should not be kept here.

**app/**
Code for the back-end goes in here. This folder is split up into sub directories for different operations the server must perform.

**config/**
Contains core configuration files

**server.js**
The main server file which starts everything up

**app/api/**
Modules that handle endpoints which our front-end application will request data from

**app/models/**
Modules for handling db interactions

**app/services/**
Background services that the server runs

**app/utilities/**
Sort of a "miscellaneous" folder for supporting modules