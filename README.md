# Trigger
Trigger About Befor and After DML Operation 



public class BeforeUpdateTriggerHelperClass {

    Public void UpdateWebsite(Map<Id, Account> oldAccMap,List<Account> accList){
        List<Account> updateAccounts = new List<Account>();
        for(Account NewAccounts:accList){
           Account oldAccounts = oldAccMap.get(NewAccounts.id);
            system.debug('Account Old Value is ='+ oldAccounts);
          system.debug('Account New value is ='+ NewAccounts);

            if (oldAccounts.Phone != NewAccounts.Phone){
                NewAccounts.Website='www.sahil.Dongre.com';
                updateAccounts.add(NewAccounts);
            }
                
            }
        }

    Public Void UpdateAccountData(Map<Id, Account>OldAccmap, List<Account>OldAccList){
        List<Account> UpdatedAccountData =New List<Account>();
        for(Account NewAccountList:OldAccList){
            
            Account oldAccountData = OldAccmap.get(NewAccountList.Id);
            if(oldAccountData.Type !=NewAccountList.Type){
                NewAccountList.Sic='123456';
                UpdatedAccountData.add(NewAccountList);
            }
        }
    }
   
//Your Company wants to ensure that the shipping address of an
// Account record is always in sync with the billing address

    Public void UpdateAccAddress(Map<Id, Account> AccMap, List<Account> AccList){
        
        List<Account> UpdateAcList= new List<Account>();

        for(Account NewAccounts: AccList){
            Account OldAccount = AccMap.get(NewAccounts.Id);
            if(OldAccount.BillingCity !=Null || oldAccount.BillingCity !=oldAccount.ShippingCity){
                NewAccounts.ShippingCity = NewAccounts.BillingCity;
                UpdateAcList.add(NewAccounts);
            }
            if(OldAccount.BillingStreet !=null || OldAccount.BillingStreet !=oldAccount.ShippingCity){
                NewAccounts.ShippingStreet = NewAccounts.BillingStreet;
                UpdateAcList.add(NewAccounts);
            }
            if(OldAccount.BillingStreet !=Null || OldAccount.BillingStreet !=oldAccount.ShippingStreet){
                NewAccounts.ShippingStreet = NewAccounts.BillingStreet;
                UpdateAcList.add(NewAccounts);
            }
            if(OldAccount.BillingState !=Null || OldAccount.BillingState != oldAccount.ShippingState){
                NewAccounts.ShippingState = NewAccounts.BillingState;
                UpdateAcList.add(NewAccounts);
            }
           if(OldAccount.BillingCountry !=Null || OldAccount.BillingState != oldAccount.ShippingCountry){
                NewAccounts.ShippingCountry = NewAccounts.BillingCountry;
               UpdateAcList.add(NewAccounts);
            }
           if(OldAccount.BillingPostalCode !=Null || OldAccount.BillingPostalCode != oldAccount.ShippingPostalCode){
                NewAccounts.ShippingPostalCode = NewAccounts.BillingPostalCode;
               UpdateAcList.add(NewAccounts);
            }
       }
    }
    }
