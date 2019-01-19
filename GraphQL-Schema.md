# DealIn GraphQL Schema

## schema {
	query: Query
	mutation: Mutation
	subscription: Subscription
}

## Object Types

### type Address {
	latitude: Float!
	longitude: Float!
	streetAddress: String
	city: String
	zip: String
	country: String!
}

### type Business {
	id: ID!
	merchantId: ID!
	email: AWSEmail!
	businessName: String!
	description: String!
	address: Address!
	photoID: String!
	category: businessCategory!
	deals: [Deal]
}

### type Cashier {
	id: ID!
	merchantId: ID!
	businessId: ID!
	username: String!
}

### type Customer {
	id: ID!
	email: AWSEmail!
	eosAccountName: String!
	deviceToken: String!
}

### type MerchantPaymentId {
	id: ID!
	merchantId: ID!
}

### type CustomerProfileData {
	email: String!
}

### type Deal {
	id: ID!
	description: String!
	businessId: ID!
	merchantId: ID!
	milestone: Int!
	ticker: String!
	rewardValue: Float!
	address: Address
	budget: Float!
	dealExpiryDate: AWSDateTime!
	rewardExpiryDate: AWSDateTime!
	photoID: String!
}

### type Merchant {
	id: ID!
	email: AWSEmail!
	business: [Business]
}

### type MerchantWallet {
	id: ID!
	merchantId: ID!
	eosAccountName: String!
	activepublicKey: String!
	ownerpublicKey: String!
	encrptedActivePrivateKey: String!
	encryptedOwnerPrivateKey: String!
}

### type PaymentCard {
	cardType: String
	cardholderName: String
	customerId: String
	createdAt: AWSDateTime
	token: String
	updatedAt: AWSDateTime
	expirationDate: String
}

### type Reward {
	id: ID!
	rewardedDeal: Deal!
	rewaredCustomer: Customer!
	transactionHash: String!
	date: AWSDateTime
}

### union SearchResult = 
        Business | Merchant

### type Topic {
	topicId: ID!
	topicName: String!
	topicArn: String!
	merchantId: String!
}

### type Transaction {
	id: ID
	amount: String
	merchantAccountId: String
	paymentInstrumentType: String
	createdAt: AWSDateTime
	updatedAt: AWSDateTime
}

### type cashierSearchResult {
	reachedEnd: Boolean
	cashiers: [Cashier]
}

### type dealSearchResult {
	deals: [Deal]
	reachedEnd: Boolean
}

### type merchantBlockhainAccount {
	id: ID!
	assignedKeyId: ID
	merchantID: ID!
	eosAccountName: String!
}

### enum targetCustomerType {
	unknown
	existingCustomer
}

### enum businessCategory {
	finance
	retail
	travel
	ticketing
	healthcare
	supplychain
	ecommerce
	music
}

This is the list of supported business categories.


## Mutations

### type Mutation {
####	addAccountToCognitoGroup(
            groupName: String!, 
            username: String!
        ): Boolean

####	createMerchantPaymentID(
            merchantId: ID!, 
            email: String!
         ): MerchantPaymentId
	
####        deleteMerchantPaymentID(
            merchantId: ID!): MerchantPaymentId

####	createMerchantAccount(id: ID!, 
            email: AWSEmail!
        ): Merchant

####	updateMerchantProfileData(
            id: ID!, 
            email: AWSEmail
        ): Merchant
	
####        updateBusinessProfileData(
		id: ID!,
		email: AWSEmail,
		description: String,
		businessName: String,
		address: AddressInput,
		photoID: String,
		cateogry: businessCategory
	): Business

####	createBusinessProfile(
		merchantId: ID!,
		email: AWSEmail!,
		description: String!,
		businessName: String!,
		photoID: String!,
		address: AddressInput!
	): Business
	
####        updateBusiness(
              id: ID!, 
              businessName: String, 
              category: String
        ): Business
	
####        createBusinessCashier(
		id: ID!,
		merchantId: ID!,
		businessId: ID!,
		username: String!
	): Cashier
	
####        updateBusinessCashier(
		id: ID!,
		username: String
	): Cashier

####	deleteBusinessCashier(
               id: ID!
        ): Cashier

####	createMerchantEOSWallet(
               merchantId: ID!
        ): MerchantWallet
	
####        createBusinessDeal(
		description: String!,
		businessId: ID!,
		merchantId: ID!,
		milestone: Int!,
		ticker: String!,
		rewardValue: Float!,
		budget: Float!,
		address: AddressInput!,
		dealExpiryDate: AWSDateTime!,
		rewardExpiryDate: AWSDateTime!,
		photoID: String!
	): [Deal]
	
####        updateDealProfileData(
		id: ID!,
		description: String,
		milestone: Int,
		ticker: String,
		rewardValue: Float,
		budget: Float,
		dealExpiryDate: AWSDateTime,
		rewardExpiryDate: AWSDateTime
	): Deal
	
####        createNotificationTopic(
                user_id: String!, 
                topicName: String!
         ): Topic

####	createBusiness(
		businessName: String!,
		email: String!,
		merchant: String!,
		address: Address!,
		category: String!
	): Business

####	addUserToken(
                deviceToken: String!, 
                user_id: String!
         ): User

####	subscribeUserToTopic(
                topicArn: String!, 
                user_id: String!
        ): String

####	sendNotificationToUser(
                title: String!, 
                message: String!, 
                endpointArn: String!
         ): String

####	sendNotificationToTopic(
               title: String!, 
               message: String!, 
               topicArn: String!
         ): String

####	createMerchantEOSAccount(
		id: ID!,
		merchantId: ID!,
		assignedKeyId: ID!,
		eosAccountName: String!
	): merchantBlockhainAccount

####	sendEmailToUser(
		type: String!,
		to: String!,
		senderAddress: String!,
		subject: String!,
		body: String!
	 ): String

####	addPaymentCard(
                merchantId: String!, 
                nonceFromTheClient: String!
        ): PaymentCard

####	deletePaymentCard(
                theToken: String!
        ): Boolean

####	makePayment(
                merchantId: String!, 
                amount: String!
        ): Transaction

####	issueLoyaltyToken(
                totalSupply: String!, 
                eosAccountName: String!, 
                memo: String, 
                ticker: String!, 
                milestone: Float!, 
                rewardValue: Float!, 
                budget: Float!, 
                expiryDate: Date!, 
                rewardExpiryDate, Date!
        ): TokenIssue!

####	transferLoyaltyToken(
		merchantId: ID!
		customerId: ID!
		dealID: ID!
		quantity: Int!,
		memo: String
	): TokenIssue


####	changeCustomerVerificationStatus(
                id: ID!, 
                status: String!
        ): Customer

####	updateCustomerProfileBlockchainAccount(
                customeId: ID!, 
                eosAccountName: String!, 
                activePublicKey: String!, 
                ownverPublicKey: String!
        ): Customer

}

## Queries
### type Query {
####	getMerchantPaymentID(
               merchantId: ID!
        ): MerchantPaymentId

####	getCustomerVerificationStatus(
               id: ID!
        ): String

####	getUserByEmail(
              email: String!
        ): User!

####	getTopic(
             topicId: ID!
        ): Topic!

####	getBusiness(
            id: ID!
        ): Business!

####	getAllUsers: 
            [User]

####	getUsersByRole(
            role: String!
        ): [User]

####	getAllTopics: 
            [Topic]

####	getMerchantProfileData(
            id: String!
        ): Merchant

####	getAllMerchantTopics(
            merchantId: String!
        ): [Topic]

####	getAllMerchantBusinesses(
            id: String!
         ): [Business]

####	getBusinessProfileData(
            id: ID!
         ): Business!

Set refers to the current set of results as this is a pagination result. When you reach the end of the results,you receive reachedEnd=true as part of the response. If no limit is supplied or no set is supplied, you receive all results. If the set supplied exceed the number of possible sets,given the limit supplied , you would receive an empty array. However,if the limit supplied exceeds the number of items,you receive all items and also end=true as part of the response

####	getAllBusinessDeals(
             businessId: ID!, 
             limit: Int, 
             set: Int
        ): dealSearchResult

####	getBusinessActiveDealsTotal(
             businessId: ID!
        ): Int

####	getAllBusinessCashiers(
             businessId: ID!, 
             limit: Int, 
             set: Int
        ): cashierSearchResult

####	searchBusinessDeals(
		businessId: ID!,
		query: String!,
		limit: Int,
		set: Int
	): dealSearchResult

####	getMerchantEOSWallet(
                merchantId: ID!, 
                encryptedWalletPassword: String!
        ): MerchantWallet

####	getCurrentMonthBusinessActiveDealsDelta(
                businessId: ID!
        ): Int

####	getMerchantCreatedDealsTotal(
               merchantId: ID!
        ): Int

####	getMerchantActiveDealsTotal(
               merchantId: ID!
        ): Int

####	getCurrentMonthMerchantCreatedDealsDelta(
               merchantId: ID!
        ): Int

####	getCurrentMonthMerchantActiveDealsDelta(
               merchantId: ID!
        ): Int

####	getMerchantPayments(
               customerId: ID!
        ): [Transaction]

####	getClientToken: 
        String!

####	getInvoicePDFFile(
               customerId: ID!
        ): String!

####	getMerchantEOSKeys(
               merchantId: ID!
        ): MerchantKeys
}


## Subsrptions
### type Subscription {

####	onUpdateBusiness: Business
		@aws_subscribe(mutations: ["updateBusiness"])

####	onCreateBusiness: Business
		@aws_subscribe(mutations: ["createBusiness"])

####	onDealExpiryBusinessActiveDealsTotal: [Deal]
		@aws_subscribe(mutations: ["createBusinessDeal"])

####	onDealExpiryMerchantActiveDealsTotal: [Deal]
		@aws_subscribe(mutations: ["createBusinessDeal"])

####	onDealExpiryCurrentMonthMerchantActiveDealsDelta: [Deal]
		@aws_subscribe(mutations: ["createBusinessDeal"])

####	onDealCreationCurrentMonthMerchantCreatedDealDelta: [Deal]
		@aws_subscribe(mutations: ["createBusinessDeal"])

####	onDealCreationMerchantCreatedDealsTotal: [Deal]
		@aws_subscribe(mutations: ["createBusinessDeal"])
}
