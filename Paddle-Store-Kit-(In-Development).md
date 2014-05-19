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
`- (void)PSKProductPurchased:(PSKReceipt *)transactionReceipt`
You can use this delegate method to both verify the transaction (if required) as well as deliver the product to the user.
An example of this would be:
```obj-c
	- (void)PSKProductPurchased:(PSKReceipt *)transactionReceipt {
	//See documentation section 'Verifying Receipts'
	
        //Receipts contain the purchase/product id so you are able to deliver the purchase
        if ([transactionReceipt.productId isEqualToString:@"12345.1"]) {
            //In app purchase '1' for product '12345' has been purchased. Enable feature.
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
	for (PSKReceipt *receipt in receipts) {
            //Find appropriate receipt

        }
```

#### Find receipt for particular product
You can also request a receipt for a particular product. For example:
```obj-c
	PaddleStoreKit *psk = [PaddleStoreKit sharedInstance];
	PSKReceipt *receipt = [psk receiptForProductId:@"productId"];
```

#### Verify a receipt
PSKReceipt objects provide you with:
* productId (NSString) - The full product id is in the format: app_product_id.purchase_id (e.g 1234.1)
* token (NSString) - This is the token that was generated when PSK first verified the receipt
* userId (NSString) - This is the Paddle user_id of the purchaser. You can use this if you have user accounts in your app and would like to relate purchases to users
* lastActivated (NSDate) - Depending on your requirements you can use this to re-verify a receipt after a period of time

```obj-c
    receipt.delegate = self;
    if ([[receipt token] length] != 0) {
        NSTimeInterval diff = [[NSDate date] timeIntervalSinceDate:[receipt lastActivated]]/60;
        //If receipt was last verified over 12 hours ago
        if (diff > 720) {
            [receipt verify];
        } else {
            //Deliver product
        }  
    }
```

When `verify` is called on a PSKReceipt object, it will call one of two delegate methods on completion:
`- (void)verificationSuccess:(id)receipt;`
`- (void)verificationFail:(id)receipt;`
Both of these delegate methods will return the receipt object which can use the process above to double check verification.


### Other Methods
PSK also provides two other delegate methods to help with further implementation.

#### Cancel
Whenever a user cancels any part of the process, the delegate method `- (void)PSKDidCancel`.
You can use this for many reasons, such as providing help to user or re-directing to a different purchase at a lower price.

#### Errors
Any errors, either PSK/Paddle specific or generic (such as lack of internet connection, etc) will be returned via the `- (void)PSKDidFailWithError:(NSError *)error` delegate method, always returning a valid NSError object.

PSK/Paddle specific errors will use the domain `Paddle`, a list of error codes can be found here:
- 100: Unable to find requested license
- 101: Bad method call
- 102: Bad api key
- 103: Timestamp is too old or not valid
- 104: License code has already been utilised
- 105: License code is not active
- 106: Unable to find requested activation
- 107: You don't have permission to access this resource
- 108: Unable to find requested product
- 109: Provided currency is not valid
- 110: Unable to find requested purchase
- 111: Invalid authentication token
- 112: Invalid verification token


