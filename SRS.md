                                   North South University

             
                            Software Requirements Specification
                                          For
                            Android Online Shopping Application

                            Prepared by     
                                          1. Milon Hossain (1610497042)
                                          2. Md.Taufikul Islam (1621593042)
                                          3. Mehbuba Zabyn (1611968642)



Table of Contents

1.Introduction 
                         1.1 Purpose
                         1.2 Scope

2.Overall Description
                         2.1 Business object Model Survey
                         2.2 Use-Case Model Survey
                                         2.2.1 Actors

3.Specific Requirements 
                         3.1 Use-Case Reports
                                         3.1.1 Customer Use-Case
                                         3.1.2 Customer with Premium account use-cases 
                                         3.1.3 User use-cases
                                         3.1.4 Admin use-cases

                        3.2 Supplementary Requirements  
                                          3.2.1 System Platform
                                          3.2.2 Communication Protocol
                                          3.2.3 Security



Software Requirements Specification

1.	Introduction
 
   1.1	     Purpose
                  The purpose of this document is a definition of general requirements of online shopping system. 
                  Here we presented functional and nonfunctional requirements. In overall description part we 
                  describe the several activity models with state and activity diagrams. In the last part we 
                  describe nonfunctional requirements of the online  shopping system.

   1.2       Scope
                   The document is developed within the framework of the  Online shopping project on the basis of 
                   standard pattern RUP and intended for use by participants and auditors of our project.

2.       Overall Description 
                                                                
             System that is described in this document is an online shopping system that allows customers easily
             add shopping cart facility for own sites. Online shopping  system will be a website that will be 
             placed outside customer site and will allow add ability for sites visitors perform shopping without 
             significant changes of customer sites. Users will be able to select some  products from customer 
             site,Then user will be redirected to order area inside online shopping 
             system site and will be able to refine order. It includes ability modify products quantity, enter 
             delivery details, use vouchers and enter payment info. Customer will be able to visit system admin 
             area and collect users orders. Customer will process orders and payments manually, for free account, 
             or customer may upgrade account to premium type and use external payment processing system. Also 
             admin area will allow for customer set-up own account that means ability define rules for order price 
             calculations(with shipping value, tax,  discounts, vouchers), modifying look and feel(fonts, colours, 
             buttons) and localization (currency, messages) for user order area, define participation in affiliate  
             programmers. System also will include set of additional services like ability subscribe to mailing 
             list, participate in message board conversation, generating HTML code for site.       

    2.1   Business Object model Survey

             The business object model represents main business object of the system. The main business object in 
             business object model is Order, that include set of attributes – status, list of products, invoice 
             and delivery address, payment info, and price – sub-total price, taxes, shipping price, discounts and 
             total price. Order controller is set of logic that manipulate with order. Notification controller 
             sends user and customer notification about creating new order event and order status changed events. 
             System has several boundaries that presented as web-interface: Customer admin area has link or button 
             in customer site that initiate creating new order (or adding new product to existing order), and user 
             order area where user may edit products quantity, enter invoice/deliver details and credit card info.


    2.2   Use-Case Model Survey

          2.2.1      Actors:
                          The actors are: Customer, User, Admin.

          2.2.1.1     Customer
                          Person who owns some website and would add shopping facility for own site with the help 
                          of online shopping system. Customer just need to create account into system website, 
                          set-up it, and insert special HTML code into own site pages that give site users ability 
                          order products directly from this site. Standard customer account is free.


          2.2.1.2     User 
                         User is the customer site visitor who uses Online shopping service to perform shopping 
                         with the help of online Shopping system.

          2.2.1.3     Admin
                         This is the person who able to review list of registered customers and, in particular 
                         credit card info for customers with premium account.


3.          Specific Requirements 

    3.2         Supplementary Requirements

          3.2.1      System platform
                         Online Shopping System will be based on the Java Servlets/JSP and RDBMS platform. All 
                         system functionality will be available via Web-browser (user and customer interface) and 
                         e-mail clients (for mail notifications).



          3.2.2     Communication protocol 
                         The user front-end has to be available via HTTP. To gain a security protected 
                         communication the confidential data will be transmitted via SSL protocol.

          3.2.3    Security 
                All private data like passwords and credit cart info must be stored in encrypted form.



            






                   
                   
                 

          
