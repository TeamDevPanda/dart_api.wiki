# Users Resources

* **Allowed Method**  
All this below method are on the url: [http://localhost:9090/api/teampanda/0.1/users](http://localhost:9090/api/teampanda/0.1/users)

    - **GET**  
        Get allow you to get all the users.  
        You can pass some optional parameter :  
    
        * **limit**  
            It is used when you want to have limited number of user returned by the API.
            - _example_ :  
                [http://localhost:9090/api/teampanda/0.1/users?limit=10](http://localhost:9090/api/teampanda/0.1/users?limit=10)  
                Return only ten users.

        * **offset**  
            It is used when you want the API skip the first x users.
            - _example_ :  
                [http://localhost:9090/api/teampanda/0.1/users?offset=10](http://localhost:9090/api/teampanda/0.1/users?offset=10)  
                Skip the ten users and return all the rest.


    - **POST**  
        Post allow you to create a new user  
        **Required field not defined yet** 

    - **PUT**  
        Put allow you to update an existing user, you have to pass an id in the url like this:  
        * _example_ :  
            [http://localhost:9090/api/teampanda/0.1/users/:id](http://localhost:9090/api/teampanda/0.1/users/:id)  
            Where :id is a valid  
            **Required field not defined yet** 


    - **DELETE**  
        Delete allow you to delete an existing user, you have to pass an id in the url like this:  
        * _example_ :  
            [http://localhost:9090/api/teampanda/0.1/users/:id](http://localhost:9090/api/teampanda/0.1/users/:id)  
            Where :id is a valid id.  
            **Required field not defined yet** 


* **Allowed Action**  
    - **Login**  
        Login return to you a token if the authentification successed.  
        * _example_ :  
            [http://localhost:9090/api/teampanda/0.1/users/login](http://localhost:9090/api/teampanda/0.1/users/login)  
        **Required field not defined yet** 

