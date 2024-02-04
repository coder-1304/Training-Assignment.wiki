## Activity 1

    Order Id: HWMDEMO1000
    Order Status: Created
    Order Items: any two products from catalog.
    Order Items Status: Created
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Visa 4111 1111 1111 1111
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

#### XML Data 
``` xml
<entity-engine-xml>     
<OrderHeader 
    orderId="HWDEMO1000" 
    statusId="ORDER_CREATED" 
    createdBy="marktailor" 
    currencyUom="USD" 
    entryDate="2024-01-25 12:08:41.485" 
    grandTotal="1190.37" 
    invoicePerShipment="Y" 
    orderDate="2024-01-25 12:08:41.485" 
    orderTypeId="SALES_ORDER" 
    originFacilityId="WebStoreWarehouse" 
    priority="2" 
    productStoreId="9000" 
    remainingSubTotal="107.37" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    visitId="10321" 
    webSiteId="WebStore"
/> 

<OrderItem 
    orderId="HWDEMO1000" 
    orderItemSeqId="00005" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="watch1" 
    quantity="2" 
    autoCancelDate="2024-02-24 12:08:42.332" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Fastrack Reflex Vox Digital Dial Unisex Watch With Silicone Strap" 
    selectedAmount="0.000000" 
    statusId="ITEM_CREATED" 
    unitPrice="130.000"
/>

<OrderItem 
    orderId="HWDEMO1000" 
    orderItemSeqId="00007" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Puma Cap" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="Test1" 
    quantity="5.000000" 
    selectedAmount="0.000000" 
    statusId="ITEM_CREATED" 
    unitPrice="11.000"
/> 

<OrderStatus 
    orderId="HWMDEMO1000" 
    orderStatusId="2500" 
    statusDatetime="2024-02-02 16:49:27.392" 
    statusId="ORDER_CREATED" 
/>


<OrderRole 
    orderId="HWDEMO1000" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 

<PostalAddress 
    address1="HotWax Media Inc." 
    address2="136 S MAIN ST #A200" 
    city="Salt Lake City" 
    contactMechId="10020" 
    countryGeoId="USA" 
    postalCode="84101" 
    stateProvinceGeoId="UT"
/> 

<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWDEMO1000" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 
<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWDEMO1000" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 

<OrderItemShipGroupAssoc 
    orderId="HWDEMO1000" 
    orderItemSeqId="00005" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderItemShipGroupAssoc 
    orderId="HWDEMO1000" 
    orderItemSeqId="00007" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWDEMO1000"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="BILLING_LOCATION"  
    orderId="HWDEMO1000"
/>

<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWDEMO1000"
/>

<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWDEMO1000"
/>

<OrderContactMech 
    contactMechId="10021" 
    contactMechPurposeTypeId="ORDER_EMAIL" 
    orderId="HWDEMO1000"
/>

<OrderPaymentPreference 
    createdByUserLogin="marktailor" 
    maxAmount="2000.00" 
    needsNsfRetry="N" 
    orderId="HWDEMO1000" 
    orderPaymentPreferenceId="10013" 
    overflowFlag="Y" 
    paymentMethodId="10000" 
    paymentMethodTypeId="CREDIT_CARD" 
    presentFlag="N" 
    processAttempt="1" 
    statusId="PAYMENT_AUTHORIZED" 
    swipedFlag="N"
/> 

</entity-engine-xml>
```

### Result:
**Image 1**
![image](https://github.com/coder-1304/foundation/assets/121802518/0f82484c-d427-4b02-aa70-9d853bf734e9)


 <br/> <br/> <br/> 
**Image 2**
![image](https://github.com/coder-1304/foundation/assets/121802518/1535b9c8-890f-4fe0-95f6-b4c234d4c59c)

 <br/> <br/> <br/> 
**Image 3**
![image](https://github.com/coder-1304/foundation/assets/121802518/6f7d024d-8273-4ba4-96df-41c03028aacd)



<br/> <br/> <br/> <br/>


## Activity 2

    Order Id: HWMDEMO1001
    Order Status: Approved
    Order Items: any two products from catalog.
    Order Items Status: Approved
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT,USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - Discover
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101



#### XML Data 
``` xml
<entity-engine-xml>     
<OrderHeader 
    orderId="HWDEMO1001" 
    statusId="ORDER_APPROVED" 
    createdBy="marktailor" 
    currencyUom="USD" 
    entryDate="2024-01-25 12:08:41.485" 
    grandTotal="1190.37" 
    invoicePerShipment="Y" 
    orderDate="2024-01-25 12:08:41.485" 
    orderTypeId="SALES_ORDER" 
    originFacilityId="WebStoreWarehouse"
    priority="2" 
    productStoreId="9000" 
    remainingSubTotal="107.37" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    visitId="10321" 
    webSiteId="WebStore"
/> 

<OrderItem 
    orderId="HWDEMO1001" 
    orderItemSeqId="00005" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="watch1" 
    quantity="2" 
    autoCancelDate="2024-02-24 12:08:42.332" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Fastrack Reflex Vox Digital Dial Unisex Watch With Silicone Strap" 
    selectedAmount="0.000000" 
    statusId="ITEM_APPROVED" 
    unitPrice="130.000"
/>

<OrderItem 
    orderId="HWDEMO1001" 
    orderItemSeqId="00007" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Puma Cap" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="Test1" 
    quantity="5.000000" 
    selectedAmount="0.000000" 
    statusId="ITEM_APPROVED" 
    unitPrice="11.000"
/> 

<OrderStatus 
    orderId="HWMDEMO1001" 
    orderStatusId="2501" 
    statusDatetime="2024-02-02 16:49:27.392" 
    statusId="ORDER_APPROVED" 
/>

<OrderRole 
    orderId="HWDEMO1001" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 


<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWDEMO1001" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 
<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWDEMO1001" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 

<OrderItemShipGroupAssoc 
    orderId="HWDEMO1001" 
    orderItemSeqId="00005" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderItemShipGroupAssoc 
    orderId="HWDEMO1001" 
    orderItemSeqId="00007" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWDEMO1001"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="BILLING_LOCATION"  
    orderId="HWDEMO1001"
/>

<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWDEMO1001"
/>

<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWDEMO1001"
/>

<OrderContactMech 
    contactMechId="10021" 
    contactMechPurposeTypeId="ORDER_EMAIL" 
    orderId="HWDEMO1001"
/>



 <OrderPaymentPreference 
    createdByUserLogin="marktailor" 
    maxAmount="1068.09" 
    needsNsfRetry="N" 
    orderId="HWDEMO1001" 
    orderPaymentPreferenceId="10014" 
    overflowFlag="Y" 
    paymentMethodId="10001" 
    paymentMethodTypeId="CREDIT_CARD" 
    presentFlag="N" 
    processAttempt="1" 
    statusId="PAYMENT_AUTHORIZED" 
    swipedFlag="N"/> 

</entity-engine-xml>
```

### Result:

**Image 1**
![image](https://github.com/coder-1304/foundation/assets/121802518/284224b0-585a-4c18-a349-164348074ed2)



 <br/> <br/> <br/> 
 
**Image 2**
![image](https://github.com/coder-1304/foundation/assets/121802518/975f5ec5-649e-4247-b9c7-1c89cc216862)


 <br/> <br/> <br/> 
 
**Image 3**
![image](https://github.com/coder-1304/foundation/assets/121802518/b4ade567-d68a-4ff8-8a56-1e9075bf5ad3)


 <br/> <br/> <br/> <br/>


## Activity 3


    Order Id: HWMDEMO1001
    Order Status: Cancelled
    Order Items: any two products from catalog.
    Order Items Status: Cancelled
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: FEDEX Ground
    Billing Method: COD
    Billing Address:
    HotWax Media Inc.
    136 S MAIN ST #A200
    Salt Lake City, UT, USA
    Zip: 84101
    Phone: 877.736.4080

#### XML Data 
``` xml
<entity-engine-xml> 
<OrderHeader 
    orderId="HWMDEMO1002" 
    statusId="ORDER_CANCELLED" 
    createdBy="marktailor" 
    currencyUom="USD" 
    entryDate="2024-01-25 12:08:41.485" 
    grandTotal="1190.37" 
    invoicePerShipment="Y" 
    orderDate="2024-01-25 12:08:41.485" 
    orderTypeId="SALES_ORDER" 
    originFacilityId="WebStoreWarehouse" 
    priority="2" 
    productStoreId="9000" 
    remainingSubTotal="107.37" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    visitId="10321" 
    webSiteId="WebStore"
/> 

<OrderItem 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00005" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="watch1" 
    quantity="2" 
    autoCancelDate="2024-02-24 12:08:42.332" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Fastrack Reflex Vox Digital Dial Unisex Watch With Silicone Strap" 
    selectedAmount="0.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="130.000"
/>

<OrderItem 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00007" 
    changeByUserLoginId="johnhays" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Puma Cap" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="Test1" 
    quantity="5.000000" 
    selectedAmount="0.000000" 
    statusId="ITEM_CANCELLED" 
    unitPrice="11.000"
/> 


<OrderRole 
    orderId="HWMDEMO1002" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 

<PostalAddress 
    address1="HotWax Media Inc." 
    address2="136 S MAIN ST #A200" 
    city="Salt Lake City" 
    contactMechId="10020" 
    countryGeoId="USA" 
    postalCode="84101" 
    stateProvinceGeoId="UT"
/> 

<OrderItemShipGroup 
    carrierPartyId="FEDEX" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWMDEMO1002" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 
<OrderItemShipGroup 
    carrierPartyId="FEDEX" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWMDEMO1002" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 

<OrderItemShipGroupAssoc 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00005" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderItemShipGroupAssoc 
    orderId="HWMDEMO1002" 
    orderItemSeqId="00007" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWMDEMO1002"
/>

<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWMDEMO1002"
/>

<OrderContactMech 
    contactMechId="10020" 
    contactMechPurposeTypeId="BILLING_LOCATION"  
    orderId="HWMDEMO1002"
/>


<OrderContactMech 
    contactMechId="10023" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWMDEMO1002"
/>

<OrderContactMech 
    contactMechId="10021" 
    contactMechPurposeTypeId="ORDER_EMAIL" 
    orderId="HWMDEMO1002"
/>


<OrderRole 
    orderId="HWMDEMO1002" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 

<OrderPaymentPreference 
    orderId="HWMDEMO1002" 
    createdByUserLogin="marktailor" 
    maxAmount="1370.64" 
    orderPaymentPreferenceId="10000" 
    overflowFlag="N" 
    paymentMethodTypeId="EXT_COD" 
    presentFlag="N" 
    statusId="PAYMENT_NOT_RECEIVED" 
    swipedFlag="N"
/> 

</entity-engine-xml>
```

### Result:

![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/6079f1a0-7935-4282-9e71-56dedd1ad46a)




 <br/> <br/> <br/> 
 
![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/a223015b-3ae5-4302-9bba-88e232165e7f)


 <br/> <br/> <br/> 
 
![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/15edbba9-cd81-4f37-bdd1-12ac1bd2b501)



 <br/> <br/> <br/> <br/>



## Activity 4

    Order Id: HWMDEMO1001
    Order Status: Completed
    Order Items: any two products from catalog.
    Order Items Status: Completed
    Customer Name: Mark Tailor
    Shipping Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667
    Email Address: mark.tailor@hotwaxmedia.com
    Shipping Method: UPS Ground
    Billing Method: Credit Card - AMEX
    Billing Address:
    HotWax Media Inc.
    307 W 200 S
    Suite 4003
    Salt Lake City, UT
    Zip: 84101
    Phone: 888.405.2667

    OrderShipment:

    shipmentId: HwmDemo1000


#### XML Data 
``` xml
<entity-engine-xml> 
<OrderHeader 
    orderId="HWJDEMO1003" 
    statusId="ORDER_COMPLETED" 
    createdBy="marktailor" 
    currencyUom="USD" 
    entryDate="2024-01-25 12:08:41.485" 
    grandTotal="1190.37" 
    invoicePerShipment="Y" 
    orderDate="2024-01-25 12:08:41.485" 
    orderTypeId="SALES_ORDER" 
    originFacilityId="WebStoreWarehouse" 
    priority="2" 
    productStoreId="9000" 
    remainingSubTotal="107.37" 
    salesChannelEnumId="WEB_SALES_CHANNEL" 
    visitId="10321" 
    webSiteId="WebStore"
/> 

<OrderItem 
    orderId="HWJDEMO1003" 
    orderItemSeqId="00005" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="watch1" 
    quantity="2" 
    autoCancelDate="2024-02-24 12:08:42.332" 
    changeByUserLoginId="marktailor" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Fastrack Reflex Vox Digital Dial Unisex Watch With Silicone Strap" 
    selectedAmount="0.000000" 
    statusId="ITEM_COMPLETED" 
    unitPrice="130.000"
/>

<OrderItem 
    orderId="HWJDEMO1003" 
    orderItemSeqId="00007" 
    changeByUserLoginId="marktailor" 
    correspondingPoId="" 
    isModifiedPrice="N" 
    isPromo="N" 
    itemDescription="Puma Cap" 
    orderItemTypeId="PRODUCT_ORDER_ITEM" 
    prodCatalogId="Clothing" 
    productId="Test1" 
    quantity="5.000000" 
    selectedAmount="0.000000" 
    statusId="ITEM_COMPLETED" 
    unitPrice="11.000"
/> 

<OrderStatus 
    orderId="HWJDEMO1003" 
    orderStatusId="2601" 
    statusDatetime="2024-02-02 16:49:27.392" 
    statusId="ORDER_COMPLETED" 
    statusUserLogin="marktailor"
/>



<OrderRole 
    orderId="HWJDEMO1003" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 

<OrderItemShipGroup 
    carrierPartyId="FEDEX" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWJDEMO1003" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 
<OrderItemShipGroup 
    carrierPartyId="UPS" 
    carrierRoleTypeId="CARRIER" 
    contactMechId="10014" 
    isGift="N" 
    maySplit="N" 
    orderId="HWJDEMO1003" 
    shipGroupSeqId="00021" 
    shipmentMethodTypeId="GROUND" 
/> 

<OrderItemShipGroupAssoc 
    orderId="HWJDEMO1003" 
    orderItemSeqId="00005" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderItemShipGroupAssoc 
    orderId="HWJDEMO1003" 
    orderItemSeqId="00007" 
    quantity="5.000000" 
    shipGroupSeqId="00021"
/>

<OrderContactMech 
    contactMechId="10030" 
    contactMechPurposeTypeId="SHIPPING_LOCATION" 
    orderId="HWJDEMO1003"
/>

<OrderContactMech 
    contactMechId="10031" 
    contactMechPurposeTypeId="PHONE_SHIPPING" 
    orderId="HWJDEMO1003"
/>

<OrderContactMech 
    contactMechId="10030" 
    contactMechPurposeTypeId="BILLING_LOCATION"  
    orderId="HWJDEMO1003"
/>


<OrderContactMech 
    contactMechId="10031" 
    contactMechPurposeTypeId="PHONE_BILLING" 
    orderId="HWJDEMO1003"
/>

<OrderContactMech 
    contactMechId="10021" 
    contactMechPurposeTypeId="ORDER_EMAIL" 
    orderId="HWJDEMO1003"
/>


<OrderRole 
    orderId="HWJDEMO1003" 
    partyId="10001" 
    roleTypeId="PLACING_CUSTOMER"
/> 

<OrderPaymentPreference 
    createdByUserLogin="marktailor" 
    maxAmount="3.14" 
    needsNsfRetry="N" 
    orderId="HWJDEMO1003" 
    orderPaymentPreferenceId="19962" 
    overflowFlag="Y" 
    paymentMethodId="10010" 
    paymentMethodTypeId="CREDIT_CARD" 
    presentFlag="N" 
    processAttempt="1" 
    statusId="PAYMENT_AUTHORIZED" 
    swipedFlag="N"
/> 


<Shipment 
    shipmentId="HwjDemo1000" 
    destinationContactMechId="9015" 
    destinationTelecomNumberId="9025" 
    estimatedShipCost="12.10" 
    originContactMechId="9200" 
    originFacilityId="WebStoreWarehouse" 
    originTelecomNumberId="9201" 
    partyIdFrom="Company" 
    partyIdTo="10001" 
    primaryOrderId="HWJDEMO1003" 
    primaryShipGroupSeqId="00001" 
    shipmentTypeId="SALES_SHIPMENT" 
    statusId="SHIPMENT_SHIPPED"
/>

<ShipmentStatus 
    shipmentId="HwjDemo1000" 
    statusDate="2024-02-02 16:35:39.627" 
    statusId="SHIPMENT_SHIPPED"
/>

</entity-engine-xml>
```

### Result:

![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/c85a6bc0-9d9c-4154-9cee-f36d3700b1c9)



 <br/> <br/> <br/> 
 
![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/6f9706dd-25d1-4cfb-beba-a7040d21f285)


 <br/> <br/> <br/> 
 
![image](https://github.com/coder-1304/Training-Assignment/assets/121802518/539ecf2c-25a8-45f9-aae3-fb094a277cd1)


 <br/> <br/> <br/> <br/>


