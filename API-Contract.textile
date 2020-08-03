API Contract

Model
class User {
 private UUID id;
 private Enum userType; // admin , buyer, seller
 private Boolean active // true, false
 private String username;
 private Date dateCreated;
 private Date dateModified;
 private String password;
 private String email;
 private String address1;
 private String address2;
 private String city;
 private String state;
 private String country;
 private Intger zipcode;
}

class Post {
 private UUID id;
 private UUID userId;
 private String title;
 private Intger bedroom;
 private Integer bathroom;
 private Integer price;
 private String address1;
 private String address2;
 private String city;
 private String state;
 private String country;
 private Intger zipcode;
 private String note; 
 private Date dateCreated;
 private Date dateModified;
}


Account Service
POST /api/v1/account/sign-up
GET /api/v1/account/sign-in
PUT /api/v1/account/update 

Posting Service
POST /api/v1/posting/create
GET /api/v1/posting/getById // detail info
GET /api/v1/posting/getAll?limit=10&page=0 // brief info // sort // limit = 10 // page = 0
PUT /api/v1/posting/editById 
DELETE /api/v1/posting/deleteById
