# Salon Scheduler

An interactive command-line program that books salon appointments. It is written in Bash and stores customers, services, and appointments in a PostgreSQL database. Built for the freeCodeCamp Relational Database certification.

## What it does
- Shows a menu of available services and checks that the customer picks a valid one
- Asks for a phone number and recognizes returning customers
- Saves new customers, then asks for an appointment time and records it
- Prints a confirmation message with the service, name, and time

## Built with
Bash, PostgreSQL, SQL

## Skills practiced
- Designing a database with customers, services, and appointments tables
- Validating user input in a shell script
- Running SQL SELECT and INSERT queries from Bash

## How to run
1. Create the database from `salon.sql`.
2. Run `./salon.sh` and follow the prompts.
