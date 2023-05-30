package com.example.realtorAnalytics;

import javafx.application.Platform; 

import org.junit.jupiter.api.BeforeAll;

import static org.junit.Assert.*;

public class UserTesting {

@BeforeAll
static void initJfxRuntime() {

    Platform.startup(() -> {});

}


@org.junit.Test
public void getFirstName() {

    User user = new User("firstname","lastName","zxc","123qweasd",1000,0,1000);
    assertEquals("firstname", user.getFirstName());

}


@org.junit.Test
public void setFirstName() {

    User user = new User("firstname","lastName","zxc","123qweasd",1000,0,1000);
    assertEquals("firstname", user.getFirstName());

}


@org.junit.Test
public void setUserName() {

     User user = new User("firstname","lastName","zxc","123qweasd",1000,0,1000);  
         assertEquals("zxc", user.getUserName());

}

@org.junit.Test
public void getPassword() {

     User user = new User("firstname","lastName","zxc","123qweasd",1000,0,1000);
    assertEquals("123qweasd",user.getPassword());

}

<img width="1265" alt="209428321-379fae5b-6dd5-49c6-88ae-114693997d26" src="https://github.com/rhythmxqq/RealtorAppJavafx/assets/96514857/f2d40e77-585f-4fa3-abc1-e82fc6bb2af9">
