Yii2-users
=======================
Module for manage users and their rights with the support of registration through social services and assigned to each user more than one social service.

Abilities
---------
1. User registration
![](http://i.imgur.com/M58wyvs.png)
1. Authorization by email
1. Change Password
1. Password recovery
1. Changing e-mail. Confirmation will be sent to the old and new address
1. Registration and authorization through social networks with the ability to bind several different social networking accounts to a one account on the site
1. Usual registration with e-mail Confirmed
1. Editing RBAC structure and user rights via the GUI

Installation
------------

The preferred way to install this extension is through [composer](http://getcomposer.org/download/).

Either run

```
php composer.phar require --prefer-dist budyaga/yii2-users "*"
```

or add

```
"budyaga/yii2-users": "*"
```

to the require section of your `composer.json` file.


Usage
-----