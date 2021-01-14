PATH: 
    "/login"
PARAMS: 
    email: String
    password: String
RETURN:
    Map[
          JWT_Token: String -> token : String,
          TTL: String -> ttl_expiry: Integer   
       ]


PATH: 
    "/register"
PARAMS: 
    email: String
    password: String
RETURN:
    Map[
          message: String -> code : String,
          http_code: String -> code: String   
       ]

PATH: 
    "/forgotpassword"
PARAMS: 
    email: String
    new_password: String
RETURN:
    Map[
          message: String -> code : String,
          http_code: String -> code: String   
       ]

PATH: 
    "/verify/<verification_code>"
PARAMS: 
    None
RETURN:
    Map[
          message: String -> code : String,
          http_code: String -> code: String   
       ]

PATH: 
    "/getAdminUsers"
PARAMS: 
    None
RETURN:
    Map[
          data: String -> data : List[CustomUser],
          http_code: String -> code: String   
       ]


PATH: 
    "/getUnvalidatedUsers"
PARAMS: 
    None
RETURN:
    Map[
          data: String -> data : List[CustomUser],
          http_code: String -> code: String   
       ]

PATH: 
    "/createSubCategory"
PARAMS: 
    name: String
    user_id: Integer
RETURN:
    Map[
          data: String -> data : SubCategory,
          http_code: String -> code: String   
       ]

PATH: 
    "/getSubCategories"
PARAMS: 
    user_id: Integer
RETURN:
    Map[
          data: String -> data : List[SubCategory],
          http_code: String -> code: String   
       ]

PATH: 
    "/deleteSubCategory"
PARAMS: 
    subcategory_id: Integer
RETURN:
    Map[
          data: String -> data: SubCategory,
          http_code: String -> code: String   
       ]

PATH: 
    "/getOrder"
PARAMS: 
    order_id: Integer
RETURN:
    Map[
          data: String -> data : Order,
          http_code: String -> code: String   
       ]

PATH: 
    "/createItem"
PARAMS: 
    category: String
    name: String
    price: Float
    stock: Integer
    desc: String
    discount: Float
    subcategory_id: Integer    
    
RETURN:
    Map[
          data: String -> data : Item,
          http_code: String -> code: String   
       ]

PATH: 
    "/updateItem"
PARAMS: 
    category: String
    name: String
    price: Float
    stock: Integer
    desc: String
    discount: Float
    subcategory_id: Integer    
    
RETURN:
    Map[
          data: String -> data : Item,
          http_code: String -> code: String   
       ]

PATH: 
    "/deleteItem"
PARAMS: 
    item_id: Integer 
    
RETURN:
    Map[
          data: String -> data : Item,
          http_code: String -> code: String   
       ]


PATH: 
    "/transfertokens"
PARAMS: 
    senderEmail: String 
    receiverEmail: String
    amount: Integer 

    
RETURN:
    Map[
          data: String -> transaction_id : String,
          http_code: String -> code: String   
       ]

