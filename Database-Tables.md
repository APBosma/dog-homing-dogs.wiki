# Mini Dictionary

AI = Auto Increments 

NN = Not Null

PK = Primary Key

FK = Foreign Key


## Account

Description: Has all account information except login

Primary Key: account_id

Foreign Keys: none

Columns:
* account_id (PK, int, AI)
    * The ID corresponding to the account
* type (text, NN)
    * The account type (Either shelter owner or it isn't)
* firstname (text, NN)
    * First name of the account holder
* lastname (text, NN)
    * Last name of the account holder
* email (text, NN)
    * email of the account holder
* phone (text, NN)
    * phone number of the account holder
* street1 (text, NN)
    * Street the account holder lives on
* datetime_created (text)
    * When the account was created
* datetime_modified (text)
    * The last time the account was modified (Password changed, etc.)

## Shelter

Description: Has all information for the shelter

Primary Key: shelter_id

Foreign Keys: account_id (referenced from Account table)

Columns:
* shelter_id (int, PK, AI)
    * Unique ID associated with the shelter
* name (text, NN)
    * Name of the shelter
* email (text, NN)
    * Shelter's contact email
* phone (text, NN)
    * Shelter's contact phone
* street1 (text, NN)
    * Street address of shelter
*street2 (text)
    * Optional second part of shelter's street address (ie. building number)
* city (text, NN)
    * City shelter is in
* state (text, NN)
    * State the shelter is in
* zip (text, NN)
    * zipcode of shelter
* account_id (int)
    * account ID of the shelter's owner
* date_shelter_added (text)
    * When shelter was added to the database
* no_kill (bool, NN)
    * If the shelter is no kill
* max_dogs (int, NN)
    * Max number of dogs the shelter can hold
* max_cats (int, NN)
    * Max number of cats the shelter can hold
* dogs (bool, NN)
    * Can the shelter take dogs
* cats (bool, NN)
    * Can the shelter take cats
* shelterPasscode (int, NN)
    * Passcode new accounts can input when signing up to associate their account with the shelter 
    * Set during shelter setup by owner

## Animal

Description: Has all animals in the database with their information and shelter

Primary Key: animal_id

Foreign Keys: shelter_id (referenced from Shelter table)

Columns:
* animal_id (int, PK, AI)
    * unique ID associated with the animal
* shelter_id (int)
    * ID of the shelter the animal belongs to
* name (text, NN)
    * Name of the animal
* type (text, NN)
    * Species (Dog, cat, lizard, etc.)
* breed (text, NN)
    * Breed of the animal
* sex (text, NN)
    * Sex of the animal
* foster (int, NN)
    * Closer to a boolean (0 or 1)
    * Shows if animal is available for foster
* adopt (int, NN)
    * Closer to a bool (0 or 1)
    * Shows if animal is available for adoption
* status (text, NN)
    * Just a quick summary users can put on how the animal is doing
* date_time_arrived (text, NN)
    * When the animal arrived at the shelter
* chipped (bool, NN)
    * Is the animal chipped
* date_last_vet_visit (text, NN)
    * When animal's last vet visit was
* vaccines (bool, NN)
    * If vaccines are complete
* spayed_neutered (bool, NN)
    * If the animal is spayed/neutered

## ShelterOwner

Description: This table just connects the shelter owner's account to the shelter

Primary Key: shelter_id, account_id

Foreign Keys: shelter_id (referenced from Shelter table), account_id (referenced from Account table)

Columns:
* shelter_id (int)
    * Shelter the owner owns
* account_id (int)
    * Account of the shelter owner

## Login

Description: Holds the login information for users, more info on use in [Login/Signup](https://github.com/APBosma/dog-homing-dogs/wiki/API-Login-Register-Explanation)

Primary Key: id

Foreign Keys: shelter_id (referenced from Shelter table)

Columns:
* id (int, PK, AI)
    * ID of the account
* username (text, unique, NN)
    * Username for the account
* password (text, NN)
    * Password for the account
    * Stored hashed
* shelter_id (int)
    * ID of the shelter the account is associated with
* type (text, NN)
    * Account type
