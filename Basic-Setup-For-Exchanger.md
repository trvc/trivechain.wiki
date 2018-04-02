# Prerequisites
- Make sure your trivecoin node is running (Refer to [Controlling Trivechain](https://github.com/trvc/trivecoincore/blob/master/doc/controlling_trivechain.md) doc)

# Registering Customer Wallet
You can register one or more wallet address for your customer, with their unique identifier on your system, such as their email address. Customer can deposit their trivecoin into the generated address, account balance will be tracked individually.

| JSON-RPC Command | Parameters | Response |
|--|--|--|
| getaccountaddress | email | the customer wallet address |

eg: `getaccountaddress user@gmail.com`

response: `TRYM2o3M8jxXjYCVM2BSX3aE3R24PStBLU`

# Getting Customer Balance
To get the account balance per customer, execute the following command:

| JSON-RPC Command | Parameters | Response |
|--|--|--|
| getbalance | account | account balance |

eg: `getbalance user@gmail.com`

response: `0.00000000`

# Withdrawal
Customer withdrawal involves transferring fund from your trivecoin node to their external wallet address. You can specify to pay the transaction fee from the withdrawal amount.

| JSON-RPC Command | Parameters | Response |
|--|--|--|
| sendmany | account_email {"address":amount} minconf addlockconf "comment" ["address"] | transaction id |

eg: `sendmany user@gmail.com "{\"TRYM2o3M8jxXjYCVM2BSX3aE3R24PStBLU\":0.01}" 1 false "" "[\"TRYM2o3M8jxXjYCVM2BSX3aE3R24PStBLU\"]"`

response: `749350b22b8e05531feaa7729e73965ce051bc9b31cefa9d172be66e7ed73da5`