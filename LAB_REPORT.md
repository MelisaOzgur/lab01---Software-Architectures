# SE 3006 Software Architecture - Lab 01 Report

## Student Information

**Name:** Melisa Özgür  
**Student ID:** 220716717  
**Course:** SE 3006 Software Architecture  
**Lab:** Lab 01

## Objective

The objective of this lab is to understand layered architecture in pure Java without using frameworks. The project focuses on strict layering and manual dependency injection.

## Architecture Overview

The project has three layers:

- **Presentation Layer:** Handles user requests and knows only the Business layer.
- **Business Layer:** Contains application logic and knows only the Persistence layer.
- **Persistence Layer:** Stores and retrieves data and knows nothing about upper layers.

## Tasks Completed

- Implemented `findById` and `save` methods in `ProductRepository`
- Injected `ProductRepository` into `OrderService`
- Implemented `placeOrder` logic in `OrderService`
- Injected `OrderService` into `OrderController`
- Implemented `handleUserRequest` with `try-catch`
- Wired all objects in `Main`
- Tested the system with sample requests

## Class Summary

- **ProductRepository:** Stores and updates product data
- **OrderService:** Checks stock, reduces stock, and saves updates
- **OrderController:** Handles requests and prints success/error messages
- **Main:** Creates and connects all layers, then runs test scenarios

## Conclusion

This lab helped me understand how layered architecture works in pure Java. I also practiced manual dependency injection and saw how responsibilities are separated between layers.
