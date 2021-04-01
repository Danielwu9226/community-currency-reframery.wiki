# 1. Introduction
## 1.1 Purpose
The purpose of the SRS document is to provide a complete description of the requirements in order to design an effective application to make nonmonetary transactions between user-to-user and businesses-to-users.

The intended audiences of this document are all stakeholders for this project including the front-end UI team, Reframery technical team, Reframery research team, as well as Dr. Jacques Carette. 

## 1.2 Scope
The new Reframery DANC Coin cryptocurrency will be developed and first deployed in one Canadian city (Hamilton, Ontario) and advanced to other cities in the country and the rest of the world. The system specified in this document pertains only to blockchain and functionality of the back-end of the system; database, cryptocurrency and transaction behaviors. The system excluded any hardware and front-end components and specifications to operate the system. 

The goal is to create a back-end system to fulfill all front-end user interface functionalities and ultimately creating a trusted software to make easy nonmonetary transactions between parties without the third party system. 

## 1.3 Definitions, Acronyms, and Abbreviations 
### 1.3.1 Definitions
The following definitions will be assumed throughout the rest of the document. 

|Term| Definition|
|------| ----|
|API| Application Programmable Interface |
|Attack| Process of gaining unauthorized access in the system|
|Clean Data| To check the data for inconsistencies and for ways to optimize the storage and retrieval of the data|
|Consent| Agreement of users to share personal data|
|OAuth| Industry standard protocol for authorization|
|UI| User interface|
|User| The DANC coin minors|
|Smart Contract |A self-executing contract with the terms of the agreement between buyer and seller being directly written into lines of code. The code and the agreements contained therein exist across a distributed, decentralized blockchain network. [1] |

### 1.3.2 Acronyms, and Abbreviations 
|Term| Definition|
|------| ----|
|API|Application Programmable Interface|
|AWS|Amazon Web Services|
|CRUD|Create, Read, Update and Delete|
|DB|Database|
|ETH|Ethereum|
|FINTRAC|Financial Transactions and Reports Analysis Centre of Canada|
|JWT|JSON Web Token|
|JSON-RPC|Remote Procedure Call|
|MSB|Money Service Business|
|N/A|Not Available|
|ORM|Object Relational Mapper|
|PL/pgSQL|Procedural Language / PostgreSQL|
|PoC|Proof of Concept|
|QR Code|Quick Response Code|
|SQL|Structured Query Language|
|UI|User interface|
|URL|Uniform Resource Locator|

## 1.4 Overview 
There are multiple parts of this document. First part will provide an overall description of the system-to-be, it will begin with the methodologies used, as well as any programming library collection, frameworks, API, and the necessary technical and cloud tooling for the system to operate correctly. The product’s assumptions, characteristics, constraints, dependencies, functions will be examined. The second part of the document will specify the requirements for the system-to-be. Document both functional and non-functional requirements required of the system. 

# 2
## 2.1 Product Perspective
The product will be a new program designed completely from the ground up. It will be the backend which will consist of the blockchain, customer information database, and the API. The backend will be linked to the frontend (to be completed by a separate team) via the API. The backend will be built off of an Ethereum blockchain and will allow for the transactions of the virtual currency to occur. The customer information database will consist of the user’s information (name, phone number, etc.). 

![Product Perspective Flow Diagram](https://github.com/Danielwu9226/community-currency-reframery/blob/master/Images/ProductPerspective.JPG)

## 2.2 Product Functions
- Login: The user will authenticate themselves via the login system that was created by the frontend team to enter into their account.
- View current assets: Once logged in, the user can see their account information such as their current funds.
- Buy products: The user can view from a list of items and add it to the cart for checkout.
- Sell products: The user can list an item for sale which other customers can purchase.
- View history: The user can also see the history of the transaction completed.
- Transfer funds: The user will be able to send or receive funds from other customers who also use the application.

![Product Functions Flow Diagram](https://github.com/Danielwu9226/community-currency-reframery/blob/master/Images/ProductFunctions.JPG) 

##  2.3 Product Constraints
- Interface: Ensured API connects with front-end as front-end is will be handled by separate team
- Client: Any requirements that Professor Benson and his team must be met. Currently, we are mandated to have the backend be based on blockchain model and a functioning API that connects to UI
- Environment: It must function on mobile devices for customers to use.
- Standards Compliance: These were issued by the software teams of their corresponding software:
      - ETH standards compliance
      - PostgreSQL standards compliance
      - AWS standards compliance
- Schedule: The final deadline for this course is April 5, 2021, hence it must be completed within 6 months with no extensions as mandated by Professor Carette.
- Budget: Client has the finances to fund the project for the next 2 years. However, given this project will be conducted under the course, there are no monetary constraints for this program.

## 2.4 User Characteristics
There are two types of user classifications for this application, administrator, and customer.
 - Admin: This group will consist of the developers, the client, and the support team. They will be given top access to modify and support the application.
Top security privileges will be provided.
Root access privileges will be given.
- Customers: This group will be composed of all the actual users of the application. All customers will be given same level access and no individual will be given special accounts.  
Basic application access will be provided.
 This group will be using the application the most often.
 Regardless of education level or experience, all customers will be treated equally and given the same privileges.

##  2.5 Assumptions and Dependencies
- Hardware: The customers must have functioning mobile devices to use this application, and/or access to a capable PC for running a web browser.
- Software: These are the programs planned on being used to create the backend:
 PostgreSQL: Will be used to create the database to hold the customer user information
 ETH platform: Will be used to create the virtual currency.
OS: Linux
Libraries: Solidity, Flask, web3.py
Integrated Commercial Components: AWS
- Backend to Frontend communication:
There is a separate team working on the frontend hence the API created will need to function seamlessly with UI.
Will need to ensure that periodic meetings are held to validate the information being passed back and forth between frontend and backend. Update: Periodic meetings were held, on-going list of requirements updated between the two teams to ensure seamless communication. Teams constantly updated it with to-do items and completed tasks.

## 2.6 Apportioning of Requirements

|Function| Software Element| Explanation|
|------|------|------|
|Login| API, PostgreSQL database, AWS| Once user enters credentials, API will communicate that with the backend which will then be verified via the customer information database|
|Viewing Profile| PostgreSQL database, AWS| Customer database will hold information on users such as name, phone number, assets, email address, password, home address|
|Transfer Funds| Ethereum| Will be the foundation of where blockchain will sit and allow for transfer of currency to occur from customer to customer.|

##  2.7 Stakeholders
- Clients:
Dr. Ana Cristina O. Siqueira, Cotsakos College of Business
Will be overseeing the overall project and will provide guidance for the application. Any requirements that she provides must be accommodated.
Dr. Benson Honig, Teresa Cascioli Chair in Entrepreneurial Leadership
Will be overseeing the overall project and will provide guidance for the application. Any requirements that he provides must be accommodated.
- Customers:
This project is being developed for the users of the application. See user section for further details.
- Other Stakeholders:
Aquafina
Front-end team that is developing the UI for the application.
Dr. Jacques Carette, McMaster University
Professor for the Computer Science capstone course. Dr. Carette approves of the project milestones and final grades.
Academic Integrity Officer, McMaster University
Monitors academic work at McMaster University to ensure that the work produced is original and has not been copied from other sources. If the officer deems the work to be academically dishonest, then the project will be halted
- The Users:
Users will be selected from the Hamilton region to utilize the application. The group selected will be used for testing the application to get a better idea of the popularity in terms of user demand, functionality in terms of how resourceful the application will be, and the overall composite of the application.
- Maintenance Users and Service Technicians:
There is no maintenance or support currently for the application as it is in the development phase. The application will be turned over to the client after it is demonstrated to the stakeholders in April, where the clients will determine the course of action required for further support. 
- Backend Development Team:
BlockChainBoyz:
Back-end team that is developing the Ethereum blockchain application, user database, transaction logs, etc.

# 3
## 3.1 External Interfaces 
### 3.1.1 User interfaces (“API that you will offer to the UI”)
|ID| App Function| Functionality 
|-----|-----|-----|
(REST API offered to frond end)|Description/Rationale| Data Needed & Returned|
|3.1.1-1|Login|Post|Gives users the ability to login to their accounts.| Data needed: Email, Password Data returned: JWT |
|3.1.1-2|User Information|Get, Post, Put, Delete|Gives users the ability to create an account, view account information, update account information, and delete accounts. |Data needed: Email/Password/Phone number/Name/Address Data returned: Email/Password/Phone number/Name/Address |
|3.1.1-3|Currency operations|Get, Post|Gives users the ability to make a transaction and view previous transactions.|Data needed: Receiver user email, DANC coin amount Data returned: DANC balance |

- Design:
 > Data Representation:
Type of User Information - may vary based on how much intel client wants to store.
Link: [Type of User Information](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#type-of-user-information) 

 > Behavior: 
Log in Method - will remain the same with users inputting email and password. 
Link: [Log In Method](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#log-in-method)

API Documentation: [API Documentation](https://github.com/CharlesZhang99/community-currency-reframery/wiki/API-DOCUMENTATION)
- Code:

### 3.1.2 Hardware interfaces 

- Design:
> Hardware Specifics: 
Client accessibility – will use either mobile phones or desktop to access apps. No physical bank will exist. 
Link: [Client Accessibility](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#client-accessibility)
- Code:
> NA

### 3.1.3 Software interfaces 
|ID| Name| Purpose| Interface|
|-----|-----|-----|-----|
|3.1.3-1|Ethereum smart contract| Digital currency (DANC coin) transactions on a blockchain| The backend will interact with the blockchain smart contract using web3.py. Data will be exchanged  in JSON-RPC format. Input: wallet address of sender, wallet key of sender, wallet address of receiver, transfer amount Output: transaction hash |
|3.1.3-2|PostgreSQL|Store user information| The backend will interact with the database through the ORM using CRUD operations. Input: user information, wallet information Output: user information, wallet information |

- Design:
> Data Representation: 
Type of Currency: will remain virtual and based on specific local community’s value.
Link:[Type of Currency](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#type-of-currency)

> Configuration:
Use of Ethereum – no changes here as the entire software is currently built off of Ethereum blockchain as it has best use cases for client’s purpose. 
PostgreSQL database – user information currently stored in a PostgreSQL database, no anticipated changes for storing this information in another format. 
Frontend to Backend API Connection– connection between frontend and backend will have no changes as one depends on the other to show user information and process that user information. 
Backend to Ethereum Connection – no changes will be made here as connection is required to complete transactions. 
Link:[Use of Etheruem](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#use-of-ethereum)

#### 3.1.3-1 [Code](https://github.com/CharlesZhang99/community-currency-reframery/blob/4363c320e0c808595e95376d32a77bf8d3584dc5/backend/reframery/services/ethService.py) Explanation:
#### Establishing connection with ETH network
The backend interacts with the Ethereum network via an Ethereum node. The node we're using is provided by [infura](https://infura.io). When the connection is established, we query the network for the interface of our DANC contract. 
```python
# Connect to Ethereum node specified in config file
web3 = Web3(Web3.HTTPProvider(config["http_provider"]))
# Get the deployed DANC erc20 Ethereum contract
contract = web3.eth.contract(address=config["contract_address"], abi=config["contract"]["abi"])
```

#### Generating an Ethereum wallet
Every that signs up needs an Ethereum wallet to send and receive DANC coins.
```python
def generate_eth_account():
    """
    :description: Generate an ethereum account
    :return: Account and Address and privateKey
    """
    account = web3.eth.account.create()
    return { "address": account._address, "privateKey": account._private_key.hex() }
```
#### Transfer tokens between accounts
Sending a token transfer transaction requires 4 steps.

Step 1: 
Get nonce of sender. This is simply the transaction count. It prevents replay attacks where a transaction can be replayed again. \
Step 2:
Build the transaction using the contract's transfer function. 
```python
def transfer(senderAddress, senderPrivateKey, receiverAddress, amount):
    """
    :description: Transfer DANC tokens from sender wallet to receiver wallet
    :param senderAddress: Sender's ethereum address
    :param senderPrivateKey: Sender's etherem private key
    :param receiverAddress: Receiver's etherem address
    :param amount: Amount of DANC tokens to send
    :return: transaction hash. This can be used to look up the transaction in the blockchain.
    """
    # get the nonce of the sender's ethereum account
    nonce = web3.eth.getTransactionCount(senderAddress)

    # build the transaction to be sent to the network
    tx = contract.functions.transfer(receiverAddress, amount).buildTransaction({'nonce': nonce,'from': senderAddress})

    tx_hash = send_transaction(tx, senderPrivateKey)
    return tx_hash
```
Step 3:
Sign the transaction using the sender's private key. \
Step 4:
Send the transaction.
```python
def send_transaction(tx, key):
    """
    :description: Use the sender's private key to sign transaction and send to network
    :param tx: Transaction to be sent
    :param key: Sender's Etherem private key
    :return: Transaction hash. This can be used to look up the transaction in the blockchain.
    """
    sign_tx = web3.eth.account.signTransaction(tx, key)
    tx_hash = web3.eth.sendRawTransaction(sign_tx.rawTransaction)
    return tx_hash
```
## 3.2 Functional 
|ID| Feature| Functionality| Description|
|----|----|----|----|
|3.2-1|Login|Login to a user account| Authenticate and authorize users to access their user specific information.|
|3.2-2|Registration|Create a new user account| Creation of new user account. Sends confirmation to user |
|3.2-3|User information| Users can view and update user information.| Users need to be able to view and update personal information. |
|3.2-4|Transaction|Users can transfer digital currency to another user.| Users need to be able to transfer their digital currency to another user of the app.|
|3.2-5|Verification|Verify if data provided by the user is valid or not.| Verifies if data provided is valid or not valid. Returns error codes if it is not valid, in line with the HTTP specification.|
- Design:
> Data Representation
Type of User Information - ID, Email, Password, Username, Phone Number, Community Name, Admin, Register Time, First Name, Last Name, Birthday, Company, User Image, Validate Status, Validate Time, Banned, Manager, Address, City, Province, Country, Post Code, Shopping Cart, Items. Further items may be added as project will be on-going. 

> API for Frontend to Backend – type of variables from frontend to backend will see changes as more and more features are implemented to both ends. Type of usability is currently expanding, and hence more information will be required to be transferred from frontend to backend and vice versa. 
Link:[Type/API](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#type-of-user-information)

> Behavior: 
Transaction: users will have the ability to make transactions between accounts and view previous history. Expansion of what users can also do will be included as the client proposes other ideas. 
Link:[Transaction](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#transaction)

> Configuration:
Currency Operations – currently include having the ability to make a transaction between accounts and view previous transactions. Changes may include DANC currency to physical cash, transfer between multiple accounts at the same time, etc. 
Link:[Currency Operations](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#currency-operations)

- [Code](https://github.com/Danielwu9226/community-currency-reframery/blob/master/backend/reframery/views.py):
#### Login: 
```python
def LoginView(request):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()

    data = json.loads(request.body)
    
    params = ["email", "password"]
    validated_params = [param in data for param in params]
    if not all(validated_params):
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "400"
        })
    
    email = data['email']
    password = data['password']
    if not checkIfUserExists(email):
        return authFailedJson()
    user = getUser(email)
    if not user.check_password(password):
        return authFailedJson()

    return JsonResponse({"jwt": user.token})

    # TODO: RETURN JWT TOKEN
    return JsonResponse({"blah": "blah"})
```

#### Registration:
```python
def RegisterView(request):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    
    params = ["email", "password"]
    validated_params = [param in data for param in params]
    if not all(validated_params):
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "401"
        })
    
    email = data['email']
    password = data['password']
    if checkIfUserExists(email):
        return JsonResponse({
            "message": "User already exists.",
            "http_code": "404"
        })
    try: 
        validate_email(email)
    except:
        return JsonResponse({
            "message": "Invalid email format",
            "http_code": "401"
        })
    user = CustomUser(email=email)
    user.set_password(password)
    user.save()

    # generate an eth account
    eth_account = generate_eth_account()
    eth_address = eth_account['address']
    eth_privateKey = eth_account['privateKey']
    # create eth wallet for user
    wallet = Wallet(customUser=user, address=eth_address, private_key=eth_privateKey)
    wallet.save()

    verification_code = user.validate_code

    return JsonResponse({
        "message": "User successfully created.",
        "http_code": "200",
        "jwt": user.token
    })

    # TODO:
    # sendVerificationEmail(email, verification_code)

    return JsonResponse({
        "message": "User successfully created.",
        "http_code": "200"
    })
```

#### User Information:
```python
def ForgotPasswordView(request):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()

    data = json.loads(request.body)
    params = ["email", "password"]
    validated_params = [param in data for param in params]
    if not all(validated_params):
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "400"
        })
    email = data['email']
    password = data['password']
    
    if len(password) == 0:
        return JsonResponse({
            "message": "Password cannot be empty",
            "http_code": "401"
        })
    
    if not checkIfUserExists(email):
        return authFailedJson()
    user = getUser(email)
    same_pass = user.check_password(password)
    if same_pass:
        return JsonResponse({
            "message": "Please enter a different password",
            "http_code": "403"
            })
    user.set_password(password)
    user.save()
    return JsonResponse({
        "message": "Password successfully changed.",
        "http_code": "200"
    })

def EmailConfirmationView(request, verification_code):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    
    if len(verification_code) == 0:
        return JsonResponse({
                "message": "No verification code specified",
                "http_code": "401"
            })
    
    if isInvalidVerificationCode(verification_code):
        return verificationFailedJson()
    
    user = getUserFromVerificationCode(verification_code)
    user.validate_status = 1
    user.validate_time = datetime.now()
    user.save()
    return JsonResponse({
                "message": "Email successfully verified.",
                "http_code": "200"
            })

def GetAdminUsersView(request):
    if checkInvalidRoutes(request.method, ["POST", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = CustomUser.objects.filter(admin = 1).values()
    return JsonResponse({
                "data": [user['id'] for user in data],
                "http_code": "200"
            })

def GetUnvalidatedUsersView(request):
    if checkInvalidRoutes(request.method, ["POST", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = CustomUser.objects.filter(validate_status = 0).values()
    return JsonResponse({
                "data": [user['id'] for user in data],
                "http_code": "200"
            })

def CreateSubCategoryView(request):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    name = data['name']
    user_id = data['user_id']
    subcategory = SubCategory(name, user_id)
    subcategory.save()
    return JsonResponse({
                "data": subcategory,
                "http_code": "201"
            })

def GetSubCategoriesView(request):
    if checkInvalidRoutes(request.method, ["POST", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    user_id = data['user_id']
    result = SubCategory.objects.filter(user_id = user_id).values()
    return JsonResponse({
                "data": list(result),
                "http_code": "200"
            })

def DeleteSubCategoryView(request):
    if checkInvalidRoutes(request.method, ["POST", "PUT", "GET"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    subCategoryID = data['subCategoryID']
    SubCategory.objects.filter(id = subCategoryID).delete()
    return JsonResponse({
                "http_code": "204"
            })

def CreateItemView(request):
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    params = ["category", "name", "price", "stock", "description", 'discount', "subcategory_id", "user_id"]
    validated_params = [param in data for param in params]
    if not all(validated_params):
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "401"
        })
    
    category = data['category']
    name = data['name']
    price = data['price']
    stock = data['stock']
    desc = data['description']
    discount = data['discount']
    subcategory_id = getSubCategoryFromId(data['subcategory_id'])
    user_id = getUserById(data['user_id'])
    image = ""
    
    item = Item(category = category, name = name, image = image, price = price, stock = stock, description = desc, discount = discount, subcategory_id = subcategory_id, user_id = user_id)
    item.save()
    return JsonResponse({
            "data": item.id,
            "http_code": "201"
        })

def UpdateItemView(request):
    if checkInvalidRoutes(request.method, ["GET", "POST", "DELETE"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    item_id = data['item_id']
    category = data['category'] or None
    name = data['name'] or None
    price = data['price'] or None
    stock = data['stock'] or None
    desc = data['description'] or None
    discount = data['discount'] or None
    subcategory_id = data['subcategory_id'] or None
    
    item_list = Item.objects.filter(id = item_id)
    if not item_list:
        return JsonResponse({
            "message": "Item not found",
            "http_code": "404"
        })
    item = item_list[0]
    if category: item.category = category
    if name: item.name = name
    if price: item.price = price
    if stock: item.stock = stock
    if desc: item.desc = desc
    if discount: item.discount = discount
    if subcategory_id: item.subcategory_id = subcategory_id
    item.save()
    return JsonResponse({
        "data": item,
        "http_code": "200"
    })

def GetItemView(request):
    if checkInvalidRoutes(request.method, ["PUT", "POST", "DELETE"]):
        return handleInvalidRouteJson()
    data = request.GET
    params = ["item_id"]
    validated_params = [param in data for param in params]
    if not all(validated_params) or type(data['item_id']) != int:
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "401"
        })
    item_id = data['item_id']
    item_list = Item.objects.filter(id = item_id)
    if not item_list:
        return JsonResponse({
            "message": "Item not found",
            "http_code": "404"
        })
    item = item_list[0]
    return JsonResponse({
        "data": item.id,
        "http_code": "200"
    })

def DeleteItemView(request):
    if checkInvalidRoutes(request.method, ["POST", "PUT", "GET"]):
        return handleInvalidRouteJson()
    data = json.loads(request.body)
    params = ["item_id"]
    validated_params = [param in data for param in params]
    if not all(validated_params) or type(data['item_id']) != int:
        return JsonResponse({
            "message": "Invalid params",
            "http_code": "401"
        })
    item_id = data['item_id']
    filtered_item = Item.objects.filter(id = item_id)
    if not filtered_item:
        return JsonResponse({
                "message": "Item not found",
                "http_code": "404"
            })
    filtered_item.delete()
    return JsonResponse({
            "http_code": "204"
    })
```

Helper functions for validation:
```python
def checkInvalidRoutes(method, route_list):
    return method in route_list


def handleInvalidRouteJson():
    return JsonResponse({
        "message": "Invalid Route",
        "http_code": "401 Unauthorized"
    })


def authFailedJson():
    return JsonResponse({
        "message": "Authentication Failed",
        "http_code": "401 Unauthorized",
    })


def verificationFailedJson():
    return JsonResponse({
        "message": "Invalid Verification Code.",
        "http_code": "401 Unauthorized"
    })


def checkIfUserExists(email):
    return len(CustomUser.objects.filter(email=email)) == 1


def getUser(email):
    return CustomUser.objects.filter(email=email)[0]


def isInvalidVerificationCode(verification_code):
    return len(CustomUser.objects.filter(validate_code=verification_code)) != 1


def getUserFromVerificationCode(verification_code):
    return CustomUser.objects.filter(validate_code=verification_code)[0]

```

#### Transaction
The logic for the transaction functionality lives in 2 parts of the code base. The transaction view is responsible to receiving web requests and returns a json with the transaction id back to the frontend. It first checks for the existence of the users in the database. If both users exist, it gets the wallet information of the users from the database and calls the transfer function defined in the ethereumService. Finally the transaction hash is returned to the frontend.

```python
def TransferTokens(request):
    """
    :description: Transfer DANC tokens from sender wallet to receiver wallet
    :param request: http post request. Body contains sender email, receiver email, and amount
    :return: http response with transaction hash
    """
    # TODO: JWT TOKEN

    # only allow POST request
    if checkInvalidRoutes(request.method, ["GET", "PUT", "DELETE"]):
        return handleInvalidRouteJson()

    data = json.loads(request.body)
    senderEmail = data['senderEmail']
    receiverEmail = data['receiverEmail']
    amount = data['amount']

    # check if sender and receiver exists
    if not checkIfUserExists(senderEmail):
        return JsonResponse({
            "message": "Sender does not exist",
            "http_code": "404"
        })
    if not checkIfUserExists(receiverEmail):
        return JsonResponse({
            "message": "Receiver does not exist",
            "http_code": "404"
        })

    sender = getUser(senderEmail)
    sender_address = sender.wallet.address
    sender_key = sender.wallet.private_key

    receiver = getUser(receiverEmail)
    receiver_address = receiver.wallet.address

    # send transaction to ethereum network
    tx_hash = transfer(sender_address, sender_key, receiver_address, amount)

    return JsonResponse({
        "message": f"{tx_hash.hex()}",
        "http_code": "200"
    })
```
## 3.3
### 3.3.1 Performance
|ID| Topic| Speed and Latency Requirements| Description|
|---|---|---|---|
|3.3.1-1|Transfer DANC coin|P99.9 < 3 minute. Worst case 5 minutes. |The bottleneck of the transfer functional requirement is the Ethereum network. Transactions will be placed in a queue to be added to the next block on the ethereum network. A new block is mined every ~13 seconds[2]. However, if the network is congested (long queue), the transaction will have to wait to be added to a later block. To reduce the risk of double spending, users will need to wait for additional blocks (6 in this case[3]) to be added before the transaction is confirmed. Worst case scenario is when all other transactions are paying higher fees (gas) to be processed. The transaction will be queued indefinitely.|
|3.3.1-2|Scalability|N/A| Scalability is not a concern since the backend will be hosted on AWS. AWS automatically handles all current scalability concerns with the app. Such as automatic load balancing and sharding.|
- Design:
> Behavior:
Transfer DANC Coin – bottleneck of the system as worst case is 5 minutes per transaction. Users will prefer not to wait this long, currently exploring methods to reduce this on the backend or reduce wait time for users on the front end by accepting transactions first and then processing second. 
Link:[Transfer DANC Coin](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#transfer-danc-coin)

> Configuration:
Scalability – backend will be hosted on AWS, no changes seen here. AWS will be able to handle all current scalability concerns with the app such as automatic load balancing. 
Link:[Scalability](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#scalability)

- Code:

### 3.3.2 Security 
|ID| Topic| Prevention| Description|
|---|---|---|---|
|3.3.2-1|User login Authentication & Authorization|JWT (JSON web tokens) |Users login to their account using an email and password. Users must be logged in to make account information changes and send transactions. JWT allows users to enter email and password |
|3.3.2-2|SQL injection attack|ORM|SQL injection is one of the most common web app risks. Using an ORM prevents this type of attack|
|3.3.2-3|51% Ethereum network attack|Cost of mining power|A 51% attack on the Ethereum network may lead to a double spending risk. [5] Double spending risk occurs when a malicious actor spends their DANC coin balance twice. It can be done when the attacker controls more than 50% of the total mining power on the network. However, this is highly unlikely due to the cost of obtaining over 50% the whole Ethereum network mining power over a sustained period of time. |

- Design:
> User login Authentication & Authorization – will be prevented via JWT (JSON web tokens). Because users will login to their account using their email and password, stronger security measures will be put in place. Currently, basic security measures are in place to help prevent intruders. JWT will allow users to log in once throughout the whole session. 
Link:[User Login](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#user-login-authentication--authorization)

> 51% Ethereum Network Attack – prevention will be from the cost of mining powers. This essentially causes double spending when a malicious actor spends their DANC coin balance twice. Highly unlikely for this to occur, however given the importance of the currency to every single customer, we anticipate stronger measures potentially being put in place as we move down the road with the client.
Link:[51%](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#51-ethereum-network-attack)

> PostgreSQL database protection – will be prevented via ORM, this will help ensure that the web app risk will be mitigated. 
Link:[Postgres](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#postgresql-database-protection)

> Backend database – hosted on AWS, no changes required for security measures here as those measures are already in place by AWS.
Link: [Backend](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#backend-database)

- Code:

### 3.3.3 Reliability
P99.9 reliability needs to be maintained due to the sensitive subject of transferring digital currency. The team will take the following steps to ensure high reliability.

|ID| Topic| Description|
|---|---|---|
|3.3.3-1|Fault avoidance| Standardized programming practices such as peer reviews will be practiced to avoid bugs making its way into the codebase.|
|3.3.3-2|Fault detection| Standardized testing when committing code to the codebase.|

- Design:
> Configuration:
Fault avoidance – currently practicing standard programming practices such as peer reviews to avoid bugs in codebase. Anticipated changes seen here with more interaction with clients and their backend team to further prevent bugs and smoothen the system. 
Link:[Fault Avoidance](https://github.com/CharlesZhang99/community-currency-reframery/wiki/Design#fault-avoidance)

- Code:

### 3.3.4 Availability
P99.9 < 5 minute transaction availability needs to be maintained. Users will be using the service at all hours of the day so downtime needs to be at a minimum. AWS handles most of the availability concerns such as data duplication. However, relying on the Ethereum network poses an unpreventable availability risk. Due to this, transaction history will be backed up and archived on a regular schedule.


## 3.4 Compliance
- Need to register as Money Service Businesses (MSB).
> Need to register with FINTRAC

> Must meet all obligations under PCMLTFA and other regulations

> Must have a senior compliance officer to implement and have oversight of the compliance program.

> Develop compliance policies and procedures, which must be approved by a senior compliance officer 

> Must develop and document a risk assessment, which includes measures to mitigate risk.

> Review compliance program every two years.  

- Know Your Client Compliance: 

> Must identify the client and have personal information.

> Must record every single transaction according to Proceeds of Crime (Money Laundering) and Terrorist Financing Regulations (PCMLTFR).

> Must have ongoing monitoring to detect suspicious transactions, which need to be reported to FINTRAC.

> Re-assess client-risk based on their transactions and activities.

> Must report all transfers (within 5 days) of more than $10,000 CAD within a single transaction, or in multiple transactions over a 24 hour period.


## 3.5
### 3.5.1 Installation
Installation will occur via server environments, which will have configurations to be deployed. The deployment server URL will need to be specified, and will auto-deploy to the server URL in the .env file. A minimal server will be setup and will be deployed on AWS. The software is expected to run as the Python 3.7 interpreter runs on AWS Linux, which will be our target operating system. PostgreSQL will also run smoothly on AWS Linux.

### 3.5.2 Distribution
The code will be hosted on Github’s servers, and the AWS Linux server access will be distributed to key stakeholders. The blockchain will be distributed on the Ethereum Network, and the backend will be hosted on AWS to minimize downtime and make distribution easy, as Amazon’s servers worldwide will be able to deliver content to geographically distributed areas, due to their high amount of servers.

### 3.5.3 Maintainability
The code that will be written will use abstract classes, interfaces, have documentation, and have comments that describe the functionality of the program. This will make the code maintainable for future developers who aim to add functionality to the project.

### 3.5.4 Reusability
The project is easily reusable, as the code is stored on Github’s servers, and other developers working on the project can continue developing the codebase.

### 3.5.5 Portability
Certain parts of the software can be easily ported to other platforms, whereas other parts are not so trivial. It is easy to change the host from AWS to other platforms such as Azure. However, changing languages or frameworks is not so trivial, as changing from Flask to another backend framework will require a complete rewrite of the code. Changing to a different blockchain from the Ethereum Blockchain will be extremely difficult, as DANC coin was built using the Ethereum network. If the blockchain were to be changed, a copy of the current Ethereum blockchain would need to be stored to verify previous transactions, and going forward a new blockchain will be verifying current and future transactions. Hence, changing the blockchain would not be very easy to implement.  

### 3.5.6 Cost
|Service| Price/Month| Description|
|----|----|----|
|AWS EC2|$37.34|Amazon EC2 service on a x1.large server.|
|AWS SNS|$1.43|2000 GET / POST requests per month, 5 GB data transfer per month. |
|AWS CloudFront|$0.50|Distribute traffic to decrease page load times for users.|
|AWS RDS|$42.56|Amazon RDS service on a db.m1.small SQL database server.|
|Ethereum Network Cost|$108 |Assuming 50 transactions / month, at an average of $2.16 / transaction to be confirmed (with price of one Ethereum being 1,391.65CAD). This is a revision from the original estimated cost due to the increase of the price of Ethereum. 36,307 is used gas per transfer with DANC smart contract. Price is calculated using current Ethereum price and amount of gas used. [6]|

In total, the project is estimated to cost $189.83 per month to run on a small scale.

### 3.5.7 Deadline
The final deadline for this course is April 5, 2021, hence it must be completed within 6 months, and be presented to the key stakeholders in April 2021.

### 3.5.8 Proof of Concept
2 proof of concepts will be created and delivered, each with increasing / more refined features. Feedback for each of the proof of concepts will be taken into account from key stakeholders, to improve on the final product.

# 4. Verification
 
Manual and automated testing were both conducted. Two types of automated testing were conducted - unit testing and integration testing. Each individual functionality was tested both manually and automatically via the pytest module in Python 3. 95% code coverage was aimed for while testing functionality. Testing the authentication side of our application was done by providing mock data to see if the application responds correctly. Testing the transactions was performed carefully to ensure the correct amount of money is being transferred to the correct wallet. Apart from these, error messages were also tested to tell users if they ran into an issue, such as insufficient funds, or incorrect login credentials.  

# APPENDIX 

[1] Frankenfield, Jake. "Smart Contracts: What You Need to Know." Investopedia. August 29, 2020. Accessed October 18, 2020. https://www.investopedia.com/terms/s/smart-contracts.asp.

[2] Etherscan. “Ethereum average block time chart” etherscan Oct 18, 2020. Accessed October 18, 2020. https://etherscan.io/chart/blocktime.

[3] Stauffer, Jared. "What Is a Block Confirmation on Ethereum?" Medium. March 13, 2019. Accessed October 18, 2020. https://medium.com/@jaredstauffer/what-is-a-block-confirmation-on-ethereum-e27d29ca8c01.

[4] Auth0.com. "JSON Web Tokens Introduction." JSON Web Token Introduction. Accessed October 18, 2020. https://jwt.io/introduction/.

[5] "51% Attack." Privacy Canada. September 04, 2020. Accessed October 18, 2020. https://privacycanada.net/cryptocurrency/51-attack/.





















