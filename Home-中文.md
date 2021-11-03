欢迎查阅 dappley-java-iot wiki!

# Android SDK
Android SDK提供了接入功能：钱包地址生成、导入；账户未花费交易及余额查询；交易转账功能（与链节点通信）。

## 配置清单文件

### 权限配置

在应用的AndroidManifest.xml文件中配置权限申请。

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
由于Android6.0以上部分机型读写文件权限需要动态申请，该部分开发者需要自行处理。

### service注册

注册SDK中用到的同步数据的service，该service仅在使用本地数据模式时使用，开发者根据选择进行配置即可。

```xml
<service android:name="com.dappley.android.sdk.service.LocalBlockService" />
```

## 初始化

APP接入SDK后，需在Activity或Application中调用初始化代码，且应当仅调用一次，建议在Application中调用init函数。

> com.dappley.android.sdk.Dappley#init(Context context, DataMode dataMode) 

方法参数：
1. context： 传入getApplicationContext()即可；
2. dataMode： Dappley.DataMode.REMOTE_ONLINE或Dappley.DataMode.LOCAL_STORAGE。

其中：
- DataMode.REMOTE_ONLINE表示客户端不存储链相关的数据，所有数据以远程在线节点数据为准；
- DataMode.LOCAL_STORAGE表示本地将存储Block相关的数据，会占用移动设备存储空间，在余额查询和构建交易数据体的时候也会优先使用本地数据库的数据（数据库使用[MMKV](https://github.com/Tencent/MMKV)）。本地数据模式的代码尚不完善，建议使用REMOTE_ONLIN远程数据模式。



初始化示例：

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

使用DataMode.REMOTE_ONLINE时，需要在本地添加区块链通信节点信息配置文件，一般来说在项目app目录下的assets资源文件夹中。具体为：
1. 在项目中assets目录下新建文件server.conf（文件名必须一致）
2. 在server.conf中填入节点信息。

节点信息模板：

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
节点配置信息内容为JSON格式，不支持添加注释或修改数值类型。


## API

### 创建钱包

> com.dappley.android.sdk.Dappley#createWallet()

支持随机生成12个单词的助记词组，并生成相应的公私钥、钱包地址address：

```java
Wallet wallet = Dappley.createWallet();
```
如需指定助记词为简体/繁体中文，可以传入语言参数（默认为英文）：
```java
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_CN);
Wallet wallet = Dappley.createWallet(MnemonicLanguage.ZH_TW);
```
助记词组为12个单词组成，中间有11个空格。开发者应当提醒用户正确存储助记词、私钥信息，如有必要，应让用户确认生成钱包操作，比如：将助记词打乱让用户重新排序、让用户复写私钥的前N位等方式，以确认用户操作谨慎、有效。

钱包基础信息管理需要开发者自行完成，SDK中提供了钱包加密、解密的接口，可供开发者使用，切勿将钱包信息明文存储在设备上。

### 扫描蓝牙钱包设备
> com.dappley.android.bleservice.service#scanBtDevices(ScanCallback scanCallback)

用于发现周围蓝牙设备，其中：
- scanCallback为蓝牙扫描回调对象.

### 停止扫描蓝牙钱包设备
> com.dappley.android.bleservice.service#stopScanBtDevices(ScanCallback scanCallback)

停止扫描周围蓝牙设备，其中：
- scanCallback为蓝牙扫描回调对象.

### 连接蓝牙设备
> com.dappley.android.bleservice.service#connect(final String address)

钱包服务对象连接蓝牙设备，其中：
- address为蓝牙设备地址;

### 初始化蓝牙设备
> com.dappley.android.bleservice.service#initialize(final String address)

钱包服务对象对蓝牙设备进行初始化，其中：
- address为蓝牙设备地址;

```java
        public void onServiceConnected(ComponentName componentName, IBinder service) {
            btWalletService = ((BleWalletService.LocalBinder) service).getService();
            btWalletService.registerWalletCb(walletCallback);
            runOnUiThread(()-> {
                btWalletService.initialize(wallet.getBtAddress());
            });
        }
```

### 导入蓝牙钱包

获取蓝牙钱包公钥
> com.dappley.android.bleservice.service#readWalletPublicKey(String address)

向蓝牙钱包服务对象发起获取公钥的申请，其中
- address为钱包地址;

返回值为CompletableFuture公钥对象。

### 从助记词恢复钱包

> com.dappley.android.sdk.Dappley#importWalletFromMnemonic(String mnemonic)

支持从助记词组恢复钱包数据，并生成相应的公私钥、钱包地址address：

```java
Wallet wallet = Dappley.importWalletFromMnemonic(etMnemonic.getText().toString());
```
如需指定助记词的语言类型，可以传入语言参数MnemonicLanguage（默认为英文）：
```java
Wallet wallet = Dappley.importWalletFromMnemonic(etMnemonic.getText().toString(), MnemonicLanguage.ZH_CN);
```

### 从私钥恢复钱包

> com.dappley.android.sdk.Dappley#importWalletFromPrivateKey(String privateKey)

支持从私钥恢复钱包数据,私钥的格式为16进制字符串。注意，从私钥恢复的钱包数据后续将无法使用及备份助记词，即不支持由私钥推导助记词。

```java
Wallet wallet = Dappley.importWalletFromPrivateKey(etPrivateKey.getText().toString());
```

### 验证钱包地址有效性

> com.dappley.android.sdk.Dappley#validateAddress(String address)

对传入的地址有效性进行校验，当返回值为true时表示该地址符合Dappley公链用户地址规范。

该接口主要应用在账户间转账时，对用户输入的收款账户地址进行初步校验。

```java
if (!Dappley.validateAddress(etToAddress.getText().toString().trim())) {
    Toast.makeText(this, R.string.note_receiver_illegal, Toast.LENGTH_SHORT).show();
    return true;
}
```
### 验证合约地址有效性

> com.dappley.android.sdk.Dappley#validateContractAddress(String address)

对传入的地址有效性进行校验，当返回值为true时表示该地址符合Dappley公链合约地址规范。

该接口主要应用在智能合约调用时，对智能合约地址进行初步校验。

```java
if (!Dappley.validateContractAddress(etContractAddress.getText().toString().trim())) {
    Toast.makeText(this, R.string.note_contract_illegal, Toast.LENGTH_SHORT).show();
    return true;
}
```
### 公钥hash转钱包地址

> com.dappley.android.sdk.Dappley#publicKeyToAddress(byte[] pubKeyHash)

个别场景中需要将UTXO中的账户地址进行显示时，可使用本接口将publicKeyHash转换为address。

### 查询账户余额

> com.dappley.android.sdk.Dappley#getWalletBalance(String address)

对当前地址在链中的余额进行查询，返回值为BigInteger对象。

需要注意的是，余额的查询一般为耗时性操作，建议在子线程中完成。

```java
new Thread(new Runnable() {
    @Override
    public void run() {
        BigInteger balance = Dappley.getWalletBalance(wallet.getAddress());
        handler.sendEmptyMessage(Constant.MSG_TRANSFER_BALANCE);
    }
}).start();
```

### 查询多个账户余额

> com.dappley.android.sdk.Dappley#getWalletBalances(List<Wallet> wallets)

支持对一组钱包进行余额查询，查询后的余额将存放入钱包的balance属性中。

需要注意的是，余额的查询一般为耗时性操作，建议在子线程中完成。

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
### 查询账户UTXO

> com.dappley.android.sdk.Dappley#getUtxos(String address, int pageIndex, int pageSize)

支持按账户查询UTXO列表信息，在必要的场合可以调用本接口展示账户余额详情。

```java
List<Utxo> utxos = Dappley.getUtxos(wallet.getAddress(), 1, 10);
```
返回值为Utxo列表，包含交易id、公钥hash、数量和索引值。

### 普通转账交易

> com.dappley.android.sdk.Dappley#sendTransaction(String fromAddress, String toAddress, BigInteger amount, BigInteger privateKey, BigInteger tip)

从fromAddress向toAddress进行定额转账，其中：
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制.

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

返回值为true时表示转账成功。由于转账提交至链节点后，还需经过验证及打包阶段，其耗时不可评测，因此，接口中的转账成功仅代表数据已提交至链节点，余额及收款账户中可能不会及时发生变化，开发者需要做好用户端的信息提示。

转账过程可能会受到网络通信影响，建议做好异常处理。

### 蓝牙钱包进行转账交易

> com.dappley.android.sdk.Dappley#sendBleDeviceTransaction(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, DeviceService deviceService)

从fromAddress向toAddress进行定额转账，其中：
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用;
- deviceService为硬件服务.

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

返回值为true时表示转账成功。转账过程可能会受到网络通信影响，建议做好异常处理。

### 智能合约交易
> com.dappley.android.sdk.Dappley#sendTransactionWithContract(String fromAddress, String contractAddress, BigInteger fee, BigInteger privateKey, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contract)

从fromAddress调用contract，其中：
- contractAddress为合约地址;
- contract为合约调用内容;
- fee为转账费用，指由fromAddress转入合约账户的代币;
- tip为交易费用，目前还未做限制;
- gasLimit为合约执行预计需要燃烧的Gas最大量;
- gasPrice为合约执行使用的Gas单价.

一个使用步数兑换代币的合约调用示例：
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
如果contract内容为合约部署脚本，且合约能够部署成功，则发送合约交易的返回值SendTxResult将会包含generatedContractAddress，即所部属合约在链中对应的合约账户地址。而普通合约交易返回值中generatedContractAddress则为空。

### 蓝牙钱包进行智能合约交易
> com.dappley.android.sdk.Dappley#sendBleDeviceTransactionWithContract(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, String contract, DeviceService deviceService) 

从fromAddress调用contract，其中：
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制;
- contract为合约调用内容;
- deviceService为硬件服务.

返回值为true时表示转账成功。

### 蓝牙钱包进行智能合约模板交易
> com.dappley.android.sdk.Dappley#sendBleDeviceDataTransactionWithContract(String fromAddress, String toAddress, BigInteger amount,  BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contractTpl, DeviceService deviceService) 

在contractTpl模板中填入设备产生的数据，然后从fromAddress调用填充后的合约，其中：
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制;
- gasLimit为合约执行预计需要燃烧的Gas最大量;
- gasPrice为合约执行使用的Gas单价;
- contractTpl为合约模板;
- deviceService为硬件服务.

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
返回值为true时表示转账成功。

### 注册钱包地址

> com.dappley.android.sdk.Dappley#addAddress(String address)

APP采用Dappley.DataMode.LOCAL_STORAGE模式时，新增钱包地址时应通知此接口，以及时下载相应的交易、余额数据。

```java
Dappley.addAddress(wallet.getAddress());
```

通常在用户创建新钱包、导入钱包时调用addAddress接口。

### 移除钱包地址

> com.dappley.android.sdk.Dappley#removeAddress(String address)

APP采用Dappley.DataMode.LOCAL_STORAGE模式时，移除旧钱包地址时应通知此接口，以及时删除关联的交易、余额数据，释放存储空间。

```java
Dappley.removeAddress(wallet.getAddress());
```

### 钱包加密存储

> com.dappley.android.sdk.Dappley#encryptWallet(Wallet wallet, String password)

APP存储钱包数据时，应采用加密的方式以保证秘钥、助记词等形式不会明文存储，Dappley SDK提供了AES加密方法加密接口，可以直接将钱包助记词和私钥加密成易于存储的字符串数据，开发者在外存或数据库中保存好加密后的钱包信息即可。

password建议让用户实时输入，并且password本身不应在设备上存储，这样才能充分降低已加密的钱包信息被破解的风险。

### 钱包数据解密

> com.dappley.android.sdk.Dappley#decryptWallet(Wallet wallet, String password)

APP调用此接口可将已加密的钱包数据恢复成Wallet对象。方法参数：

1. wallet: 由encryptWallet接口加密后生成的钱包对象，其中钱包和私钥字段为空，钱包和私钥已加密数据字段一般有内容；
2. password: 应与encryptWallet接口中的password保持一致。

返回值（钱包内的私钥或助记词）可能有两种类型：

1. null: 表示password不正确，无法解密；
2. not null value: 表示password正确，信息已解密成功。

使用示例：

```java
Wallet wallet = Dappley.decryptWallet(this.wallet, password);
if (wallet == null || wallet.getPrivateKey() == null) {
    Toast.makeText(this, R.string.note_error_password, Toast.LENGTH_SHORT).show();
    return true;
}
```


### 评估合约执行所需的Gas用量

> com.dappley.android.sdk.Dappley#estimateGas(String fromAddress, BigInteger privateKey, String contractAddress, String contract)

评估智能合约执行过程中消费的Gas数量，返回值仅是模拟执行时的用量，一般情况下与正式执行时的用量没有偏差，为保证合约能够顺利执行，建议传入比评估值更高的GasLimit。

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

通常在智能合约交易构建时调用estimateGas接口来评估Gas大概的用量，然后将返回值gasLimit作为构建智能合约交易的参数GasLimit。

### 查询Gas单价

> com.dappley.android.sdk.Dappley#getGasPrice()

查询当前时间区块链中的Gas单价。

```java
BigInteger gasPrice = Dappley.getGasPrice();
Log.info(TAG, "gasPrice: " + gasPrice.toString());
```

通常在智能合约交易构建时调用getGasPrice接口来查询当前的GasPrice，然后将返回值作为构建智能合约交易的参数GasPrice。

### 查询合约内存储的数据

> com.dappley.android.sdk.Dappley#contractQuery(String contractAddress, String key, String value)

查询存储在合约中的数据，所传入的合约地址需支持数据存储（否则查询不到数据）。在下面的示例中，已提前将数据通过合约的put方法存入区块链中，合约查询示例如：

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

支持的查询方式有两种：

- 传入了key，则按照key进行查询；
- 传入了value，没有传key，则按照value查询。

返回值ContractQueryResult包含了resultKey/resultValue字段，如果某个字段为空，则表示相应的数据在链中不存在。

### （其他蓝牙API）

### 新建硬件钱包对象
> com.dappley.java.core.service#DeviceWalletService(DeviceService deviceService)

以硬件服务对象创建钱包服务对象，其中：
- deviceService为硬件服务.

返回值为硬件钱包服务对象

### 硬件钱包对智能合约签名
> com.dappley.java.core.service#newTransaction(List<Utxo> utxos, String toAddress, BigInteger amount, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contract)

硬件钱包对contract签名，其中：
- utxos为UTXO账户对象列表，
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制;
- gasLimit为合约执行预计需要燃烧的Gas最大量;
- gasPrice为合约执行使用的Gas单价;
- contract为合约调用内容.

```java
BigInteger totalCost = getTotalUtxoCost(amount, tip, gasLimit, gasPrice);
List<Utxo> utxos = UtxoManager.getSuitableUtxos(allUtxo, totalCost);

DeviceWalletService deviceWalletService = new DeviceWalletService(deviceService);
Transaction transaction = deviceWalletService.newTransaction(utxos, toAddress, amount, tip, gasLimit, gasPrice, contract);
```
返回值为已使用硬件钱包服务签名的交易内容

### 硬件钱包设备智能合约交易
> com.dappley.java.core.service#newDeviceDataTransaction(List<Utxo> utxos, String toAddress, BigInteger amount, BigInteger tip, BigInteger gasLimit, BigInteger gasPrice, String contractTemplate)

在合约模板填入设备中产生的数据，然后硬件钱包对合约签名，其中：
- utxos为UTXO账户对象列表，
- toAddress为收币地址;
- amount为转账费用，指由fromAddress转入收币地址的代币;
- tip为交易费用，目前还未做限制;
- gasLimit为合约执行预计需要燃烧的Gas最大量;
- gasPrice为合约执行使用的Gas单价;
- contractTemplate为合约模板.
```java
        BigInteger totalCost = getTotalUtxoCost(amount, tip, gasLimit, gasPrice);
        List<Utxo> utxos = UtxoManager.getSuitableUtxos(allUtxo, totalCost);
        DeviceWalletService deviceWalletService = new DeviceWalletService(deviceService);
        Transaction transaction = deviceWalletService.newDeviceDataTransaction(utxos, toAddress, amount, tip, gasLimit, gasPrice, contractTpl);
```

返回值为已使用硬件钱包服务签名的交易内容


### 向蓝牙钱包服务对象注册回调对象
> com.dappley.android.bleservice.service#registerWalletCb(BleWalletCallback cb)

向蓝牙钱包服务对象注册回调对象，以便收到蓝牙钱包状态改变的通知，其中：
- cb为蓝牙钱包服务BleWalletCallback回调对象.

```java
	@Override
	public void onClick(View v) {
		BtDeviceCallback callback = new BtDeviceCallback(parentActivity, device.getAddress(), btWalletService);;
		btWalletService.registerWalletCb(callback);
		btWalletService.connect(device.getAddress());
	}
```

### 向蓝牙钱包服务对象注销回调对象
> com.dappley.android.bleservice.service#unRegisterWalletCb(BleWalletCallback cb)

取消向蓝牙钱包服务对象注册的回调对象，其中：
- cb为蓝牙钱包服务BleWalletCallback回调对象.

### 发起蓝牙钱包交易签名
> com.dappley.android.bleservice.service#signHashData(String address, byte[] hash)

向蓝牙钱包服务对象申请对转账或智能合约HASH值进行签名，其中
- address为钱包地址;
- hash为交易HASH值.

返回值为DeviceResult签名值对象。


### 发起蓝牙钱包设备交易签名
> com.dappley.android.bleservice.service#signWithDeviceData(String address, List<DeviceInput> inputs)

向蓝牙钱包服务对象申请签名，签名内容为转账/智能合约、并附带设备中产生的数据进行，其中
- address为钱包地址;
- inputs为交易内容各项值.

返回值为DeviceResult签名值和设备数据对象。


## 开发者Demo
[钱包SDK](https://github.com/dappley/dappley-java-iot/tree/master/android/DappleyAndroid/app)项目包含了dappley-android-sdk提供的接口使用示例，开发者可以下载项目进行体验。