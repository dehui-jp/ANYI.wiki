  
work in process.
======

# Summary
> ANYI network system is a decentralized social network composed by personal data units which managed by users themselves. The data unit represents the individual in ANYI network, the units and the connection among the units constitute the entire network.

**General principle**: like physical objects, The owner should have full authority of the personal information, such as personal basic information, social relationships, and other data.    

**Goal**: Improve the social network both online and offline by rebuilding the relationships among the individuals, based on personal information units.

**Features**:
>- Individuals manage their personal information by themselves and contact with others directly without any centered server.
>- Ensure the security of data storage and transmission by way of using the asymmetric encryption technology.
>- Achieve efficient and reasonable info resource interaction based on personal information units. 
>- Realize the circulation of reputation, help to spot fake news, amplify the effectation of reputation in the real world.
>- Realize the circulation of information resource in the social network , to maximize the benefits of social resources. 

# 1. Current social troubles
Benefit by the rapid development of the Internet and various technologies, we are enjoying the excellent convenience whether online or offline. But there still are many outdated processes and new problems which came with the reapid development.  

>- Personal information leakages occur frequently on various network platforms, It has already become a worldwide problem. Most people don't feel comfortable putting important information on social software,  and “Delete XX” movement also got mass support. The current social softwares only stay at the entertainment level, and it is difficult  for the social softwares to assist people's social life better without getting enough trust.  
>
>- Large amount of fake news and vague information on the Internet are seriously troubling us; and the bad information spread so fast that we can not protect ignorant people such as children from them.  
>
>- People identify information by relying on their own knowledge. The limitation of individuals’ judgment ability gives the fake news much space. and worse than offline, the fake news on the internet influences more widly and has a endless life cycle.  
>
>- The social environment is an important way for people to get information in daily lives. However, the information in the current social network is still in the original disordered state, and the way people obtain information has great contingency. People cannot generally and timely utilize the resource information in their social environment.  
>
>- Crisis of Confidence. The Internet makes people's social scope wider, but there is no corresponding credibility support system. People cannot know the credibility of a new friend and bear the risks of both being cheated and losing opportunities.  
>
>- When individuals contact with institutions (such as banks, post offices, governments, commercial organizations, etc.), it is a common practice to use personal sensitive information such as name, address, telephone number, and email address as keyword of the relationships. The subdivision of the life field makes the personal sensitive information widely distributed, which increases the risk of leakage of personal sensitive information. The organization also has to pay corresponding management costs and risks, and it is difficult for individuals to manage intensively.  
>
>- Nowadays, It is normal to submit personal information by filling in the application forms online or offline. Everyone suffers the process of filling out the forms and waiting in long lines for the clerks to check.It will be worse when some mistake happens.This inefficient way is wasting so much time again and again.  
>
>- Currently, all the customers’ data is stored and managed by the centralized model. individuals exist as “fragments” around various organizations. which makes personal social data is heavily dependent on the rules or lifecycle of commercial companies/software. Personal autonomy is rarely noticed in the current information world.

To solve these above, we propose this ANY network system as a solution.
# 2. Introduction
The personal information unit is the basic unit of ANYI network system. (We refer this basic unit as  node later.) The nodes are interconnected by peer-to-peer network technology (Peer To Peer) to form ANYI social network.

>The node is composed by two parts: data and software (processing of data). To ensure data security, the software part should be subdivided into intermediate software layer and application software layer.
>The asymmetric encryption technology is used to ensure the security of data storage and transmission, and the public key can be used as the ID of these explicit representative node in ANYI network.
>The peer-to-peer network technology is used to realize information interaction between nodes through unified interaction rules, thereby it can go without any center servers.
>Individual manages personal information autonomously, and ANYI community customizes and maintains the interaction rules. The software component obeys the rules can be freely provided by any software vendor. The software portion must not use the user information and keys without node owner’s permit.
## 2.1 Data
The storage and access of data is managed only by the node owner.
Data is independent of the application and users are free to choose application to manage the data.

>The data is divided into personal information (personal basic information, resource information, social information, access control, etc.) and ANYI network system setting information. Personal information is stored in encrypted form, and the data is stored in a key-value manner and defined by a unified key to ensure the independence of the node from the software application. The owner can also store any information obtained from ANYI network on the self-node. ANYI node uniformly uses asymmetric encryption to manage data, and uses the public key as the ID that uniquely identifies the individual, and the ID is used in common interaction rules such as relationship establishment, message interaction/encryption, and access control. Moreover, multiple IDs can be derived from the public key, to satisfy the anonymity requirements of certain scenarios.  
    
## 2.2 Intermediate software layer
The middle layer is responsible for data processing, network interface and application software layer interfaces.
    In the data aspect, the intermediate software layer realizes encryption/decryption of data and accesses data by using the key; in the aspect of interaction with the network, the common interaction interface of ANYI network should be realized; in the user operation interface Encapsulate data and keys to provide basic functional interfaces to the application layer.  
    
## 2.3 Application Layer Software
The application software layer uses the interface provided by the intermediate software layer to perform data processing and network interaction, and provides a user-friendly operation interface.
To ensure information security, the application layer does not directly process data and keys, nor does it directly interact with the network.
## 2.4 Basic rules of personal nodes
ANYI network system runs on a peer-to-peer network protocol and adheres to the following rules to ensure network communication:
>- When the node logs in to the network, it broadcast the IP information of the self-node to the network and refreshes the IP table which contains the IP info of the nodes related to this node.
>- The target node IP is used to send message.
>- If there is no IP of the target node, or the IP is invalid, the message will be sent by broadcast, and when a valid response is received, the IP table is updated.
>- When the node receives the connection request, the IP table will be maintained if necessary.

Information exchange rules between personal nodes:
>- Can send message proactively and have fault-tolerant processing when communication fails.
>- Receives message.
>- Synchronizes the updates in the network automatically.
>- Responds query requests: Checks the permission and returns the result automatically.  

# 3. Application scenarios of ANYI network system
## 3.1 Social network
ANYI node implements social functions by act under the common interaction rules. Everything is based on the asymmetric encryption, the rules ara also using the public keys(ID).
### 3.1.1 Establishing Relationships and Sending Messages
The two individuals establish the relationship by exchanging IDs, and manage the authorities and groups by ID.
messages between related parties are encrpyed:
The sender encrypts with the recipient's ID, a signature generated by its own private key is also attached. The receiver can decrypt the information with his private key and verify the message is not from a impostor by the signature.
### 3.1.2 Creating a group
Groups can be created and managed freely, over two people can create a group, the maximum number of groups is only determined by the administrator.
The management of the group is also based on the ID. There can be multiple administrators, and rules of the group can be freely customized. There will be no more limit from any platform, such as maximum number limit of members .
The sender uses the ID hash by all members’ ID to encrypt messages, using a multi-signature rule (1-N) with a threshold of 1, and any member contained in the hash can decrypt message.
### 3.1.3 Management of different types of information
Personal daily life information can usually be divided into the following categories:
>- private information for oneself, such as personal memos.
>- Instant information shared in a small scopes like family,friends , such as beautiful sceneries.
>- Resource information such as business related, likes job opportunities, product discount, etc.

The purpose and life circle of above information are different. ANYI nodes can manage different kind of information by classification and permission designation. For resource information, it is necessary to abey appropriate rules that others can judge if is still avalible for him/her. for most cases ,avalible period, location, target people should be clear.  The appropriate rules for different field will not be the same, They should be improved by ANYI community.
Within the permission scope, the node can obtain information updates in real time, and can search with keywords for certain resource information in the relationship scope. Every node maintances their own node well, with every detail that the owner likes others know. so everyone can get whatever by a simple search. It will be easy and friendy for every individual.  

### 3.1.4 Social network with Reputation
Credibility is an extremely important part of human social activities. Credit management in business has a long history. Personal credit management in the financial industry involves almost every social individual.
However, in the daily life, we do not have social products that can manage reputation info. And people can only use reputation info in their social networks by accident. People often miss opportunities or suffer losses because they can not get timely and effective reputation information. This also provides huge space for continued scams and fraudulent business activities.

ANYI network system seeks to achieve effective circulation of reputation information:
>- Store the reputation info on ANYI node, set the share scope for each item.
>- have people's daily activity relate with their reputation.

The circulation of reputation can make people in social networks more self-disciplined, enable people to identify a new face by referring to the reputation info in their social scope. The circulation of reputation can identify and mark the fake news and the creator, and can also amplify the influence of reputation and promote the well development of the real society.  

### 3.1.5 Management of Authority
As the amounts of information is increasing so fast that people can not catch up with. People are losing the control of massive info. we are involved in more and more social relationships in today’s era.It is necessary for us to start management of information around ourselves.
ANYI node supports flexible authority management which bases on the public key(ID) ,you can manage the authority by minimum unit: each information item.

1) Pre-set permissions, the application processes the information according to the permissions. Suitable for social relationships.
>- You can classify various kinds of  relationships.
>- You can classify different types of information.
>- You can set authority for any information (or information category).  

2) Temporary authorization. For the situations such as the submission of personal information forms to non-friendship organizations.

  
## 3.2 Individual-centric new application scenarios
### 3.2.1 One-click information submission
Submitting personal information through paper or electronic forms is a common interaction between individuals and organizations. This is common, necessary but cumbersome, and it is easy to become a bottleneck in busy places such as airports. It will be frustrating if you make some hand mistakes. 

ANYI network system can change this inefficient, error-prone, outdated approach:
>- The organization prepares the request which is available for ANYI  interface. The request contains the specific request content and associated information.
>- The user read the request with the node application, the application extracts the information in the node and generates the response content to be confirmed.
>- After node owner confirms the content and then authorizes the submission on the node application, the organization will obtain the user information immediately.

Advantages:
>- Efficient (fast, accurate): people can do the submission without filling out their basic info by hand again and again,and do not need to wait for this interaction.
>- The action records on the personal node, so that the individual begins to master his own information interaction history.
>- The organization also saves costs accordingly.

Standardization: Users have the right to know the reasons why  the organization collect these data and how these data will be used; There also should be rules to regulate if the data is properly collected and used.

### 3.2.2 Reducing the use of sensitive information & de-entity membership cards
Once one person has a node It means he has at least one ID that uniquely identifies himself. The Id can be used to establish relationships with organizations in daily life, sensitive information such as name, address, phone number, mail, etc. is not necessary any more in such situations. Reduce the  chances for the disclosure of sensitive personal information. Correspondingly, the organization side can also save cost on protecting the sensitive information collected.
And by using the node ID, the organization no longer needs to issue an entity card to the individual to build the relationship of the member.
It not only eliminates the cumbersome card management for individuals, but also saves the costs associated with card issuance on the institutional side.

When personal sensitive information is really required besides the case above, the submission should be done in the way of 3.2.1.

### 3.2.3 Individual-centered use of basic information
Ours basic data often changes. At present, our data is scattered in various organizations. When basic data changes, we need to spend considerable time and energy to synchronize the changing data. Or because the abandonment/forgetting of data synchronization with some organizations, we will be affected correspondingly, and the organizations also suffer the loss caused by the outdated data.

ANYI network system can solve this problem, in this new mode the organizations do not have to store customers’ data, they can request the data from individual’s node when it is necessary.
>- When establishing a relationship, the organization requests the user for permission of accessing certain items of data.(without collecting the data immediately).
>- When some data changes, node owner just update the node.
>- The organization request the latest data through ANYI network system when necessary.
(Personal nodes serve as the source of data and become the benchmark)

Advantages:
>- When personal data changes, The only thing for a person need to do is just updating the personal node, no longer need to worry about telling the relating organizations the change.
>- we start to be able to manage the relationships, all are stored on our personal nodes. When a certain business services are no longer needed, just disable the permission, and the corresponding organization can not obtain the data any more.
>- The organizations can reduce the period of holding customers’ information or avoid to keep it, low-risk or no risk on leaking customers’ information.
>- The organizations can avoid the loss caused by invalid information.  

### 3.2.4 Rationalization of information assets
 We are used to more and more information services without physical entities: online music, e-books, online education, insurance, and so on. These services should be considered as our assets. However, we can not process information assets like physical assets, such as transferring ownership.

ANYI network system declares the ownership of the information assets through the node ID, and the transfer of the information assets can be realized through change of the owner ID.

Let us take the Kingle e-book service as an example:  

>When Amazon delivers a book to Purchaser A, it uses A's public key to declare that the e-book belongs to A, and encrypts the e-book with A's public key. In this way, only A can decrypt the e-book.  
>    
>When A wants to give/sell the e-book to B, A requests Amazon to change the master to B. After Amazon verifies the ownership of A, uses B’s pulbic key to declare the owner of the e-book and re-encrypts the e-book with B's public key.  
>
>In this way, the e-book is effective for the new owner, meanwhile the use of the old owner of the e-book is closed.

Similarly, physical assets can also be managed by this mode. Because there is no easy-to-copy feature, the transfer of physical assets is simpler. and furthermore, the manuals, quality guarantees, etc. of physical products can aslo exist in the form of electronic information in ANYI network system, and we can get rid of the management of mass materials of various products.

## 3.3 The future of individual information management
In addition to the above cases, there should be much more possibility in all aspects of society.
In the current information age,the individuals are fragmented:
>- In the field of e-commerce, the shopping history are kept by the e-shops,  it is difficult for one person to view the shopping history of his own across the e-shops from a personal perspective.
>- In medical aspect, medical institutions have personal medical records, but we have no a good way to collect the healthy info across the medical institutions by ourselves.
>- In terms of social software, because of the existence of different social platforms, and individual preferences, restriction by the platforms came out. as the most important part, users can not manage their own social relationships easily accross the platforms.

The personal node model of ANYI network system makes it possible to personally prioritize management: store the necessary information on the personal node when interacting with organizations, so that we can manage transaction information and points status across the organizations in the e-commerce aspect; We can collect and use our own health information; we can manage social relationships naturally without being restricted by any third-party platforms.

Having an equivalence with the organizations in the information world makes it easy for people to manage themselves’ information. And based on this, we believe that we can carry out more rational changes in more fields.


# 4. Centralization
## 4.1 Commercial decentralisation
Individual users are not free to migrate data between different social platforms; they cannot freely transfer already purchased information resources (such as music and e-books); users are enduring the risks of personal information being abused and leaked; legitimate decision-making changes of commercial companies may affect ordinary users seriously(such as the termination of Yahoo Messenger)··· All kinds of restrictions and risks that are not conducive to users are the inevitable outcome of the commercial centralization model.
These are the results of commercial interests first mode. Without comprehensive change across the scope of the organization, the status quo cannot be changed or even prevented from deteriorating.

The GDPR (General Data Protection Regulations) issued by the EU gives the rules for business and organizations and rights for citizens, However, GDPR only restricts enterprises by punishment after bad things happened, there is no effective damage recovery measures.

ANYI network system separates personal data from business organizations, so that individuals will be not influenced by the business organizations whatever happen on the business organization side.

It also becomes simple that who is the owner of the data property and who should have control over the data.

## 4.2 Administrative Centralization
As mentioned in 3.2.1, we need to judge if the items collected are reasonable. that means we need the corresponding legal protection;  The legitimate enforcement agency is also neended when the information asset is treated the same as properties; When a key is lost or stolen, we need a mechanism that can be relied upon to help us recover the control of our own nodes; ANYI network system also requires a real-name authentication mechanism to meet some certain needs.

In conclusion, we need legal lawmakers and law enforcers to protect and manage the world of information assets. This responsibility should only be taken by the governments. 
# 5 Conclusion
Limited by the development of hardware and technology,the user-Server mode(both the client-sever mode and the browser-server mode) of software applications is the best solution for a long period of time: commercial companies provide the resources that not everyone can afford, such as storage, computing, security and so on;  so almost everyone can enjoy the applications easily.
However, this also has formed a situation that the users in the Internet world are fragmented, we can not go without the centering server platforms, individuals can not colloct and manage easily his own data across different servers. and anyone of us can be heavily influenced by the changes of the center platform, even the changes are legit. the problems we mentioned above are also happening in this center-platform mode. It is hard to say that we can continue to improve well in such situation.

Currently, we have got all the necessary conditions of hardware and technology to go without center-platforms.
>- The popularity of mobile devices such as smartphones has enabled people to have independent storage, computing, management and network interaction capabilities.
>- P2P network technology makes it possible for individuals on the network to communicate without the third party.
>- Asymmetric cryptography technology proves the security of information storage and transmission from theoretical and practical applications.

ANYI network system hopes to establish a new network that people can enjoy the trustful,efficient and reasonable lives.


Authors:  
    Dehui (dehui_jp@yahoo.co.jp)  
    Chuanshang (songjlx@gmail.com)

July 23, 2018