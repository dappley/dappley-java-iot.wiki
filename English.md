# Android SDK
Android SDK of dappley-java-iot provides access functions: generation and import of wallet address; inquiry of account unspent transactions and balance inquiry; transaction transfer (communication with chain nodes).

## Manifest file of Configuration

### Permission Profile

Configure the permission request in the AndroidManifest.xml file of the application.

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
Because some models of Android 6.0 and above need to dynamically apply for the permission to read and write files, developers need to deal with this part .

### service registration

Register the service that synchronizes data used in the SDK. The service is only used when the local data mode is used, and developer can configure it according to the options.
```xml
<service android:name="com.dappley.android.sdk.service.LocalBlockService" />
```

## Initialization
After the SDK is imported into the APP, the initialization code needs to be called in the Activity or Application, and it should be called only once. It is recommended to call the init function in the Application.

> com.dappley.android.sdk.Dappley#init(Context context, DataMode dataMode) 

Parameters of Method :
1. context: pass it in getApplicationContext()；
2. dataMode: Dappley.DataMode.REMOTE_ONLINE or Dappley.DataMode.LOCAL_STORAGE.

Defines:
- DataMode.REMOTE_ONLINE means that the client does not store chain-related data, and all data is subject to remote online node data;
- DataMode.LOCAL_STORAGE indicates that Block-related data will be stored in local database, which will occupy the storage space of the mobile device. The data in the local database will also be preferentially used when inquiring the balance and constructing the transaction data body (the database uses https://github.com/Tencent/MMKV ). The code of the local data mode is not perfect yet, it is recommended to use the REMOTE_ONLIN remote data mode.


Initialization example:

```java
public class AppData extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        // register dappley service
        Dappley.init(getApplicationContext(), Dappley.DataMode.REMOTE_ONLINE);
    }
}
```

When using DataMode.REMOTE_ONLINE, it need to add local configuration file of information of the blockchain communication node, the file is generally in the assets resource folder under the project app directory. 
Specifically:
1. Create a new file server.conf in the assets directory of the project (the file name must be consistent)
2.	Fill in the node information in server.conf.

Node information template:

```json
[
    {
        "host": "192.168.1.61",
        "port": 50051
    },
    {
        "host": "192.168.1.182",
        "port": 50051
    }
]
```

The content of the node configuration information is in JSON format, and it does not support adding comments or modifying the value type.


## API

### Create a wallet

> com.dappley.android.sdk.Dappley#createWallet()

It support generating 12-words mnemonic phrases randomly, and its corresponding public and private keys, wallet address addres.

```java
Wallet wallet = Dappley.createWallet();
```

If you need to specify simplified/traditional Chinese for the mnemonic words, you can pass in the language parameter (English is default):

```java
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_CN);
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_TW);
```

The mnemonic phrase consists of 12 words with 11 spaces. Developers should remind users to store mnemonic words and private key information correctly. If necessary, users should confirm the wallet generation operation, such as: app scramble the mnemonic words to allow users to reorder them, let users retype first N digits of the private key, etc. These ways confirm that the user’s operation is cautious and effective.
The basic management of wallet information needs to be done by the developer. The SDK provides  interfaces for wallet encryption and decryption. Do not store the wallet information in plaintext on the device.

### Scan for Bluetooth wallet devices
> com.dappley.android.bleservice.service#scanBtDevices(ScanCallback scanCallback)

Used to discover surrounding Bluetooth devices.

Parameters:
- scanCallback is the Bluetooth scan callback object.

### Stop scanning for Bluetooth wallet devices
> com.dappley.android.bleservice.service#stopScanBtDevices(ScanCallback scanCallback)

Stop scanning for surrounding Bluetooth devices.

Parameters:
- scanCallback is the Bluetooth scan callback object.

### Connect a Bluetooth device
> com.dappley.android.bleservice.service#connect(final String address)

The wallet service object connects to Bluetooth devices.

Parameters:
- address is the Bluetooth device address;

### Initialize  Bluetooth device
> com.dappley.android.bleservice.service#initialize(final String address)

The wallet service object initializes the Bluetooth device.

Parameters:
- address is the Bluetooth device address;

```java
        public void onServiceConnected(ComponentName componentName, IBinder service) {
            btWalletService = ((BleWalletService.LocalBinder) service).getService();
            btWalletService.registerWalletCb(walletCallback);
            runOnUiThread(()-> {
                btWalletService.initialize(wallet.getBtAddress());
            });
        }
```

### Get the public key of Bluetooth wallet
> com.dappley.android.bleservice.service#readWalletPublicKey(String address)

Initiate an application to obtain the public key to the Bluetooth wallet service object

Parameters:
- address is the wallet address;

Return value:
- The return value is a CompletableFuture public key object.

### Recover a wallet from mnemonic

> com.dappley.android.sdk.Dappley#importWalletFromMnemonic(String mnemonic)

It support recovering wallet data from mnemonic phrases and generating corresponding public and private keys, wallet address address:

```java
Wallet wallet = Dappley.importWalletFromMnemonic(etMnemonic.getText().toString());
```

If it need to specify the language type of the mnemonic phrase, app can pass the language parameter in MnemonicLanguage (English is default):
```java
Wallet wallet = Dappley.importWalletFromMnemonic(etMnemonic.getText().toString(), MnemonicLanguage.ZH_CN);
```

### Recover a wallet from private key

> com.dappley.android.sdk.Dappley#importWalletFromPrivateKey(String privateKey)

It support recovering wallet data from the private key, the format of the private key is a hexadecimal string. Note that the wallet data recovered from the private key will not be able to use and back up the mnemonic in the future, that is, it does not support the derivation of the mnemonic from the private key.

```java
Wallet wallet = Dappley.importWalletFromPrivateKey(etPrivateKey.getText().toString());
```

### Verify a wallet address

> com.dappley.android.sdk.Dappley#validateAddress(String address)

It verify the address. When the return value is true, it means that the address complies with the  address specification of Dappley public chain user account.
This interface is mainly used for preliminary verifying the receiving account address entered by the user when transferring funds between accounts.

```java
if (!Dappley.validateAddress(etToAddress.getText().toString().trim())) {
    Toast.makeText(this, R.string.note_receiver_illegal, Toast.LENGTH_SHORT).show();
    return true;
}
```

### Verify the contract address

> com.dappley.android.sdk.Dappley#validateContractAddress(String address)

It verify the contract address. If the return value is true, it means that the address complies with the address specification of Dappley public chain contract.
This interface is mainly used for preliminary verifying the smart contract address when the smart contract is called.

```java
if (!Dappley.validateContractAddress(etContractAddress.getText().toString().trim())) {
    Toast.makeText(this, R.string.note_contract_illegal, Toast.LENGTH_SHORT).show();
    return true;
}
```
### Convert Public key hash to wallet address

> com.dappley.android.sdk.Dappley#publicKeyToAddress(byte[] pubKeyHash)

When app need to display the account address of UTXO in some scenarios,  use this interface to convert publicKeyHash to address.

### Get account balance

> com.dappley.android.sdk.Dappley#getWalletBalance(String address)

It query the balance of the current address in the chain, and the return value is a BigInteger object.
It should be noted that querying  balance is generally a time-consuming operation, and it is recommended to execute it in a thread.

```java
new Thread(new Runnable() {
    @Override
    public void run() {
        BigInteger balance = Dappley.getWalletBalance(wallet.getAddress());
        handler.sendEmptyMessage(Constant.MSG_TRANSFER_BALANCE);
    }
}).start();
```

### Get multiple account balances

> com.dappley.android.sdk.Dappley#getWalletBalances(List<Wallet> wallets)

It query balances of a list of wallets, and the balance will be stored in the balance attribute of the wallet.
It should be noted that querying  balance is generally a time-consuming operation, and it is recommended to execute it in a thread.

```java
new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            wallets = Dappley.getWalletBalances(wallets);
            handler.sendEmptyMessage(Constant.MSG_HOME_LIST);
        } catch (Exception e) {
            handler.sendEmptyMessage(Constant.MSG_HOME_LIST_ERROR);
            Log.e(TAG, "run: ", e);
        }
    }
}).start();
```

### Get account UTXO

> com.dappley.android.sdk.Dappley#getUtxos(String address, int pageIndex, int pageSize)

It query list information of UTXO by account, and call this interface to display account balance details when necessary.

```java
List<Utxo> utxos = Dappley.getUtxos(wallet.getAddress(), 1, 10);
```

Return value
- The return value is a list of Utxo items, including transaction id, public key hash, quantity and index value.

### Start a normal transfer

> com.dappley.android.sdk.Dappley#sendTransaction(String fromAddress, String toAddress, BigInteger amount, BigInteger privateKey, BigInteger tip)

Transfer a specified amount from fromAddress to toAddress.

Parameters:
- toAddress is the receiving address;
- amount is the amount of transaction;
- tip is the transaction fee, currently there is no limit.

```java
boolean isSuccess = false;
try {
    SendTxResult sendTxResult = Dappley.sendTransaction(wallet.getAddress(), toAddress, amount, wallet.getPrivateKey(), tip);
    if (sendTxResult != null) {
        isSuccess = sendTxResult.isSuccess();
    }
} catch (Exception e) {
    Log.e(TAG, "tranfer: ", e);
}
```

Return value
- When the return value is true, the transfer is successful.  After the transfer is submitted to the chain node, it needs to go through the verification and packaging stage, which is time-consuming and cannot be evaluated. 
- Therefore, it only means that the data has been submitted to the chain node, and the balance and receiving account may not change in time. , The developer needs to show prompting information on the user side.
- The transfer process may be affected by network communication. It is recommended to handle exceptions.

### Start a transfer of smart contract
> com.dappley.android.sdk.Dappley#sendTransactionWithContract(String fromAddress, String contractAddress, BigInteger fee, BigInteger privateKey, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contract)

Call contract from fromAddress.

Parameters:
- contractAddress is the contract address;
- contract is the content of smart contract;
- fee is the amount of transfer, which is transferred from the fromAddress to the contract account;
- tip is the transaction fee, currently there is no restriction;
- gasLimit is the maximum amount of gas that is expected to be burned for contract execution;
- gasPrice is the gas unit price used for contract execution.

An example of a contract call that uses steps to exchange tokens:
```java
BigInteger baseFee = new BigInteger("1");
boolean isSuccess = false;
try {
    String contract = String.format("{\"function\":\"record\",\"args\":[\"%s\",\"%d\"]}", wallet.getAddress(), stepNum);
	SendTxResult sendTxResult = Dappley.sendTransactionWithContract(wallet.getAddress(), "cXuhH7BZKHuMAGtLkqyzGZWSBBSWqm19KY", baseFee, wallet.getPrivateKey(), tip, gasLimit, gasPrice, contract);
    if (sendTxResult != null) {
        isSuccess = sendTxResult.isSuccess();
		Log.info(TAG, "sendTransactionWithContract isSuccess:" + sendTxResult.isSuccess());
    	Log.info(TAG, "sendTransactionWithContract contractAddress:" + sendTxResult.getGeneratedContractAddress());
    }
} catch (Exception e) {
    Log.e(TAG, "sendTransactionWithContract: ", e);
}
```

Return value
- If the content of the contract is a contract deployment script, and the contract can be successfully deployed, the return value SendTxResult  will contain generatedContractAddress, which is the contract account address corresponding to the subordinate contract in the chain.
- The generatedContractAddress in the return value of normal transfer is empty.

### Start a transfer from bluetooth wallet 

> com.dappley.android.sdk.Dappley#sendBleDeviceTransaction(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, DeviceService deviceService)

Transfer a specified amount from fromAddress to toAddress.

Parameters:
- toAddress is the receiving address;
- amount is the transfer amount, which refers to the token transferred from fromAddress to the receiving address;
- tip is the transaction fee;
- deviceService is a hardware service.

```java
SendTxResult sendTxResult = null;
try {
	BigInteger tip = new BigInteger(String.valueOf(barTip.getProgress() + SEEK_BAR_OFFSET));
	DeviceService deviceService = new BleDeviceService(wallet, bleWalletService);
	sendTxResult = Dappley.sendBleDeviceTransaction(wallet.getAddress(), toAddress, amount, tip, deviceService);
} catch (Exception e) {
	Log.e(TAG, "transfer: ", e);
}
```

Return value
- If the return value is true, the transfer is successful. The transfer process may be affected by network communication. It is recommended to handle exceptions.

### Start a transfer of smart contract from bluetooth wallet
> com.dappley.android.sdk.Dappley#sendBleDeviceTransactionWithContract(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, String contract, DeviceService deviceService) 

Call contract from fromAddress.

Parameters:
- toAddress is the receiving address;
- amount is the transfer amount, which refers to the token transferred from fromAddress to the receiving address;
- tip is the transaction fee, currently there is no restriction;
- contract is the content of the contract ;
- deviceService is a hardware service.

Return value
- If the return value is true, the transfer is successful.

### Start a transfer of smart contract template from Bluetooth wallet
> com.dappley.android.sdk.Dappley#sendBleDeviceDataTransactionWithContract(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contractTpl, DeviceService deviceService) 

Fill in the contractTpl template with the data generated by the device , and then call the filled contract from fromAddress.

Parameters:
- toAddress is the receiving address;
- amount is the transfer amount, which refers to the token transferred from fromAddress to the receiving address;
- tip is the transaction fee, currently there is no restriction;
- gasLimit is the maximum amount of gas that is expected to be burned for contract execution;
- gasPrice is the gas unit price used for contract execution;
- contractTpl is a contract template;
- deviceService is a hardware service.

```java
SendTxResult sendTxResult = null;
try {
	BigInteger tip = BigInteger.ZERO;

	BleDeviceService bleDeviceService = new BleDeviceService(wallet, bleWalletService);
	sendTxResult = Dappley.sendBleDeviceDataTransactionWithContract(wallet.getAddress(), contractAddressStep, baseFee, tip, gasLimit, gasPrice, contractTpl, bleDeviceService);
} catch (Exception e) {
	Log.e(TAG, "sendBleDeviceDataTransactionWithContract: ", e);
}
```

Return value
- If the return value is true, the transfer is successful.

### Registere wallet address

> com.dappley.android.sdk.Dappley#addAddress(String address)

If the APP adopts the Dappley.DataMode.LOCAL_STORAGE mode, this interface should be called to get balance and download data of transation in time, when a wallet address is added.

```java
Dappley.addAddress(wallet.getAddress());
```

Return value
- This interface is usually called when the user creates a new wallet or imports a wallet.

### Remove wallet address

> com.dappley.android.sdk.Dappley#removeAddress(String address)

If the APP adopts the Dappley.DataMode.LOCAL_STORAGE mode, this interface should be called to delete balance and the associated transaction data and free  storage space in time, when the old wallet address is removed.

```java
Dappley.removeAddress(wallet.getAddress());
```

### Encrypt wallet for saving

> com.dappley.android.sdk.Dappley#encryptWallet(Wallet wallet, String password)

When the APP stores wallet data, cipher should be used to ensure that the secret key, mnemonic phrase, etc. will not be stored in plaintext. 
Dappley SDK provides an encrypting interface with the AES algorithm, which can directly encrypt the wallet mnemonic and private key into string data which can be stored easily, the developer can save the cipher of wallet information in the external storage or database.
It is recommended that the App asks user to enter the password in real time, and the password should not be stored on the device, so as to sufficiently reduce the risk of the encrypted wallet information being cracked.

### Decrypt wallet data

> com.dappley.android.sdk.Dappley#decryptWallet(Wallet wallet, String password)

APP calls this interface to restore encrypted wallet data into Wallet objects.

Parameters:
1. wallet: The wallet object generated by the encryptWallet interface, in which the wallet and private key fields are empty, but the field of private key cipher generally have content;
2. password: Should be consistent with the password in the encryptWallet interface.


Example :

```java
Wallet wallet = Dappley.decryptWallet(this.wallet, password);
if (wallet == null || wallet.getPrivateKey() == null) {
    Toast.makeText(this, R.string.note_error_password, Toast.LENGTH_SHORT).show();
    return true;
}
```

Return value
The return value (private key or mnemonic in the wallet) may be of two types:：

1. null: indicates that the password is incorrect and wallet cannot be decrypted;
2. not null : Indicates that the password is correct and the information of wallet has been decrypted successfully.

### Evaluate the amount of Gas required for contract execution

> com.dappley.android.sdk.Dappley#estimateGas(String fromAddress, BigInteger privateKey, String contractAddress, String contract)

Evaluate the amount of Gas consumed during the execution of the smart contract. The return value is only the amount during the simulation execution. Generally, there is no deviation from the amount during the formal execution. In order to ensure that  the contract can be executed successfully, it is recommended to pass a GasLimit that is higher than the estimated value.

```java
String toContract = "cWU5kmWy6iXVPkgvpegdLzS9ahinouUnue";
String contract = "{\"function\":\"put_sign\",\"args\":[\"key\",\"value\"]}";
contract = String.format(contract, wallet.getAddress(), 10);
BigInteger gasLimit = Dappley.estimateGas(wallet.getAddress(), wallet.getPrivateKey(), toContract, contract);
if (gasLimit != null) {
    Log.info(TAG, "gasLimit: " + gasLimit.toString());
} else {
    Log.info(TAG, "estimateGas failed");
}
```

Return value
- The estimateGas interface is usually called to evaluate the approximate amount of Gas during the construction of a smart contract transaction, and then the return value gasLimit is used as the parameter GasLimit for building a smart contract transaction.

### Query Gas Unit Price

> com.dappley.android.sdk.Dappley#getGasPrice()

Query the unit price of Gas in the blockchain at the current time.

```java
BigInteger gasPrice = Dappley.getGasPrice();
Log.info(TAG, "gasPrice: " + gasPrice.toString());
```

Return value
- Usually, the getGasPrice interface is called to query the current GasPrice when the smart contract transaction is constructed, and then the return value is used as the parameter GasPrice for constructing the smart contract transaction.

### Query the data in the contract

> com.dappley.android.sdk.Dappley#contractQuery(String contractAddress, String key, String value)

To query the data stored in the contract, the contract address passed in must support data storage (otherwise the data cannot be queried).

There are two supported query methods:
- If the key is passed in, the query will be performed according to the key;
- If the value is passed in, but the key is not passed, the query will be based on the value.

In the following example, the data has been stored in the blockchain in advance through the put method of the contract. 
Examples:

```java
String contractAddress = "cWU5kmWy6iXVPkgvpegdLzS9ahinouUnue";
String key = "file-name";
String value = "SHA-1-sign";
ContractQueryResult contractQueryResult = Dappley.contractQuery(contractAddress, key, null);
Log.info(TAG, "contractQuery1: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
contractQueryResult = Dappley.contractQuery(contractAddress, null, value);
Log.info(TAG, "contractQuery2: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
contractQueryResult = Dappley.contractQuery(contractAddress, key, value);
Log.info(TAG, "contractQuery3: resultKey: " + contractQueryResult.getResultKey() + ",resultValue:" + contractQueryResult.getResultValue());
```

Return value
- The return value ContractQueryResult contains the resultKey/resultValue fields. If a field is empty, it means that the corresponding data does not exist in the chain.

### (Other APIs for bluetooth wallet)

### New hardware wallet object
> com.dappley.java.core.service#DeviceWalletService(DeviceService deviceService)

Create wallet service objects with hardware service objects.

Parameters:
- deviceService is a hardware service.

Return value
- The return value is the hardware wallet service object.

### Signs a smart contracts from hardware wallet 
> com.dappley.java.core.service#newTransaction(List<Utxo> utxos, String toAddress, BigInteger amount, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contract)

The hardware wallet signs the contract.

Parameters:
- utxos is a list of UTXO account objects;
- toAddress is the receiving address;
- amount is the transfer amount, which refers to the token transferred from fromAddress to the receiving address;
- tip is the transaction fee, currently there is no restriction;
- gasLimit is the maximum amount of gas that is expected to be burned for contract execution;
- gasPrice is the gas unit price used for contract execution;
- contract is the content of the contract.

```java
BigInteger totalCost = getTotalUtxoCost(amount, tip, gasLimit, gasPrice);
List<Utxo> utxos = UtxoManager.getSuitableUtxos(allUtxo, totalCost);

DeviceWalletService deviceWalletService = new DeviceWalletService(deviceService);
Transaction transaction = deviceWalletService.newTransaction(utxos, toAddress, amount, tip, gasLimit, gasPrice, contract);
```

Return value
- The return value is the transaction content that has been signed using the hardware wallet service.

###  Signs a smart contracts with device data from hardware wallet 
> com.dappley.java.core.service#newDeviceDataTransaction(List<Utxo> utxos, String toAddress, BigInteger amount, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contractTemplate)

Fill the contract template with the data generated in the device, and then the hardware wallet signs the contract.

Parameters:
- utxos is a list of UTXO account objects;
- toAddress is the receiving address;
- amount is the transfer amount, which refers to the token transferred from fromAddress to the receiving address;
- tip is the transaction fee, currently there is no restriction;
- gasLimit is the maximum amount of gas that is expected to be burned for contract execution;
- gasPrice is the gas unit price used for contract execution;
- contract is the content of the contract.
```java
        BigInteger totalCost = getTotalUtxoCost(amount, tip, gasLimit, gasPrice);
        List<Utxo> utxos = UtxoManager.getSuitableUtxos(allUtxo, totalCost);
        DeviceWalletService deviceWalletService = new DeviceWalletService(deviceService);
        Transaction transaction = deviceWalletService.newDeviceDataTransaction(utxos, toAddress, amount, tip, gasLimit, gasPrice, contractTpl);
```
Return value
- The return value is the transaction content that has been signed using the hardware wallet service

### Register the callback object to the Bluetooth wallet service object
> com.dappley.android.bleservice.service#registerWalletCb(BleWalletCallback cb)

Register the callback object to the Bluetooth wallet service object in order to receive the notification of the status change of the Bluetooth wallet.

Parameters:
- cb is the BleWalletCallback callback object for the Bluetooth wallet service .

```java
	@Override
	public void onClick(View v) {
		BtDeviceCallback callback = new BtDeviceCallback(parentActivity, device.getAddress(), btWalletService);;
		btWalletService.registerWalletCb(callback);
		btWalletService.connect(device.getAddress());
	}
```

###  Unregister the callback object to the Bluetooth wallet service object
> com.dappley.android.bleservice.service#unRegisterWalletCb(BleWalletCallback cb)

Cancel the callback object registered with the Bluetooth wallet service object.

Parameters:
- cb is the BleWalletCallback callback object for the Bluetooth wallet service .


### Sign the hash of transfer from Bluetooth wallet
> com.dappley.android.bleservice.service#signHashData(String address, byte[] hash)

Apply to the Bluetooth wallet service object to sign the transfer or smart contract HASH value.

Parameters:
- address is the wallet address;
- hash is the transaction HASH value.

Return value:
The return value is a DeviceResult signature value object.


### Sign transfer with device data from Bluetooth wallet
> com.dappley.android.bleservice.service#signWithDeviceData(String address, List<DeviceInput> inputs)

Apply for a signature to the Bluetooth wallet service object, the signature content is the transfer/smart contract, and the data generated in the device is attached.

Parameters:
- address is the wallet address;
- inputs are the values ​​of the transaction content.

Return value:
- The return value is the DeviceResult signature value and the device data object.




## Demo for developer
[The wallet SDK](https://github.com/dappley/dappley-java/tree/master/android/DappleyAndroid/app)project contains examples of interface usage provided by dappley-android-sdk, and developers can download the project for experience.