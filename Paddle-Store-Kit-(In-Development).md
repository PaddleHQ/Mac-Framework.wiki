Paddle Framework
======================
This document outlines basic (in progress) details of implementing the Paddle Store Kit (In-App-Purchase) portion of the framework.

Please Note: Although the basic structure of implementation is in-place, some of the specific details are likely to change before release. Particularly details surrounding receipt validation and receiving successful transaction details.

## Initial Setup
Before actually implementing PSK (Paddle Store Kit) you will need to start the basic Paddle Framework. Previously this was only for licensing, which would be started using the following:
```obj-c
	[[Paddle sharedInstance] startLicensing:@"b012ef9a656a4bca5dc98b0032a1a15c" vendorId:@"91" productId:@"2" 
	timeTrial:YES productInfo:productInfo withWindow:self.window];
```

This begins the licensing process as well as starts the framework with your apiKey, vendorId and productId. In this new version, the licensing portion is optional as will future additions. Because of this, before using any feature you should set your keys, like so (inserting your keys rather than the examples shown):
```obj-c
	Paddle *paddle = [Paddle sharedInstance];
	[paddle setApiKey:@"b012ef9a656a4bca5dc98b0032a1a15c"];
	[paddle setVendorId:@"91"];
	[paddle setProductId:@"2"];
```

Following this, you are able to take advantage of any number of Paddle framework features. For example, to start the licensing process you would use:
```obj-c
	[[Paddle sharedInstance] startLicensing:productInfo timeTrial:YES withWindow:self.window];
```
If you are upgrading from a previous version of the Paddle framework you won't need to change anything. Previous methods will still work and the framework will use these to set API keys for you. However, if you're a new framework user, we recommend using the implementation outlined above.

## Implementation
PSK offers a simple implementation in which Paddle takes care of everything including verifying transactions, displaying product information and everything in-between. There is also the option to display and manage some of this yourself and simply use PSK to manage the payment process.

### Simple Implementation
Depending on your needs you can use any combination of these methods to produce the desired functionality within your app.

####  Show Store View
The quickest way to try PSK is to show the Paddle Store View. This will display a list of all products associated with your app, allow a user to view individual products and finally make a purchase. Once a user has made a purchase, a delegate method is called to give you details of the transaction.

After initial setup, to display the store view, simply use:
```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	[psk setDelegate:self];
	[psk showStoreView];
```

You can also, optionally, filter the products shown by passing an array of productId's:
```obj-c
	[psk showStoreViewForProductIds:@[@"id1", @"id2"]];
```

When a user has made a purchase, the following delegate method will be called:
`- (void)PSKProductPurchased:(NSDictionary *)productInfo transactionReceipt:(NSDictionary *)transactionReceipt;`
You can use this delegate method to both verify the transaction (if required) as well as deliver the product to the user.
An example of this would be:
```obj-c
	- (void)PSKProductPurchased:(NSDictionary *)productInfo transactionReceipt:(NSDictionary *)transactionReceipt {
	//See documentation section 'Verifying Receipts'
	if ([self validReceipt:transactionReceipt]) {
		//Receipt is valid so check product and deliver
		if ([productInfo objectForKey:kPSKProductId] isEqualToString:@"testproductid"]) {
			//product purchased is my testproduct so enable feature
		}
	}
}
```

####  Show Product
If you want to just display information about a particular product, that you know the Id of then you follow a similar process to display a single product. For example:
```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	[psk setDelegate:self];
	[psk showProduct:@"productId"];
```

Once completed this will still call the delegate method `- (void)PSKProductPurchased:(NSDictionary *)productInfo transactionReceipt:(NSDictionary *)transactionReceipt;`

#### Purchase a Product
Alternatively, you can just display a purchase view for a particular product. Again this will still call the `PSKProductPurchased` delegate method for you to deliver the product once completed.

An example of displaying a purchase view for a product would be:
```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	[psk setDelegate:self];
	[psk purchaseProduct:@"productId"];
```

### Verifying Receipts
PSK stores details of all receipts for your application allowing you to refer back to them at a later date. It also good practice to verify a receipt once returned before you deliver the purchased product.

#### Listing all receipts
You can request all locally stored valid receipts by calling `- (NSArray *)validReceipts;`. For example:
 ```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	NSArray *receipts = [psk validReceipts];
	for (NSDictionary *receipt in receipts) {
            //Find appropriate receipt

        }
```

#### Find receipt for particular product
You can also request a receipt for a particular product. For example:
```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	NSDictionary *receipt = [psk receiptForProductId:@"productId"];
```

#### Verify a receipt
There are two options when verifying a receipt for a product purchase. We recommend taking advantage of both of these options.

##### Locally
Details will be released shortly

##### Using the API
Details will be released shortly
