Envelope Manager is an extension for [Moneydance](https://moneydance.com/) to help you use the Envelope Budgeting System. It has been designed to work with Philip Stratton explanation of the system:

[![MoneyDance Tutorial #1 (fixed audio)](https://img.youtube.com/vi/eIcsMHL0NJ0/0.jpg)](https://www.youtube.com/watch?v=eIcsMHL0NJ0 "MoneyDance Tutorial #1 (fixed audio)")

The extension is quite simple, and its objective is simply to automate certain tasks that otherwise you would need to do manually.

# Usage

## Setup

The extension works for any account which has its envelopes defined as children accounts, as such:

![image](https://user-images.githubusercontent.com/12800/155205873-fabdea79-2d55-40c0-a462-9bb91cf169c6.png)

The names can be anything, they don't have to start with "Envelope". In this example, the main account is called "Checking" and it has three envelopes:

* Electricity
* Food
* House
* Internet

The extension does not (yet) help you transfer money into the envelopes, you still need to do that at the start of every month (or whatever period you use).

## Move money from envelopes to cover for uncleared expenses

As you add uncleared expenses to your main account, you will want to take money from the different envelopes to "pay" for these expenses.

To do that, go to **Extensions > Envelope Manager** and choose the account you want to manage. Once selected, you'll see a list of all your uncleared expenses. For each expense, click on the last cell (under the column named **Envelope**) to choose the envelope to use to pay for the expense:

![image](https://user-images.githubusercontent.com/12800/155206904-6fe6b08e-41ea-46e0-ad53-210432be2615.png)

Once selected, a transaction will be created automatically which looks like this:

![image](https://user-images.githubusercontent.com/12800/155207065-c9214d94-8416-493e-96fd-740374110794.png)

Do this for every expense and **Reconcile** the account.