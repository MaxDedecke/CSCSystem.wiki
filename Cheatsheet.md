CSCsystem cheatsheet

------------------ONBOARDING------------------

Neuen Verein anlegen
select * from association

INSERT into association (name, city, street, postal_code, street_number, version, number)
VALUES ('BeispielVerein', 'Regensburg', 'Graf-Zeppelin-Straße', '93053', '2C', 1, 225552311)


Neuen Admin Nutzer anlegen
select * from application_user

INSERT into application_user (id, version, hashed_password, name, profile_picture, username, association_id)
VALUES (4, 1, '$2a$10$y6P9l3xqwYFaIc8Mvvf2/eMyswjSw3Lbu2vZ1W4ks2NVxH5ja5sSm', 'Max Mustermann', 16422, 'max', 2)

-> hierbei wird hashed_password in Vorfeld über den BCryptGenerator generiert!

----------------------------------------------
