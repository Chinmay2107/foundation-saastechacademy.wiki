**# Order Data Model Activities**

**## Activity 1**

###   Order Id: WMDEMO1000
###     Order Status: Created
###     Order Items: any two products from catalog.
###     Order Items Status: Created
###     Customer Name: Mark Tailor
###     Shipping Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT, USA
###     Zip: 84101
###     Phone: 877.736.4080
###     Email Address: mark.tailor@hotwaxmedia.com
###     Shipping Method: UPS Ground
###     Billing Method: Credit Card - Visa 4111 1111 1111 1111
###     Billing Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT, USA
###     Zip: 84101
###     Phone: 877.736.4080

**XML:**
**Creating order in the order_header**
`<OrderHeader orderId="WMDEMO1000"`
 `orderTypeId="SALES_ORDER"`
 `orderName="DEMO_ORDER"`
`salesChannelEnumId="WEB_SALES_CHANNEL"`
`orderDate="2024-02-04 15:05:00"`
`createdDate="2024-02-04 15:05:00"`
`productStoreId="9000"`
`currencyUom="USD"`
`statusId="ORDER_COMPLETED"`
`createdBy="Mark.Tailor"`
`/>`

**Create two items under the given order_id**
`<OrderItem orderId="WMDEMO1000"`
`orderItemSeqId="1"`
`statusId="ITEM_CREATED"`
`productId=”100004”`
`quantity=”1”`
`unitPrice=”45”`
`/>`

`<OrderItem orderId="WMDEMO1000"`
`orderItemSeqId="2"`
`statusId="ITEM_CREATED"`
`productId="DEMO_2"`
`quantity="1"`
`unitPrice="100"`
`/>`

**Creating a party with party_type as “PERSON”**

`<Party partyId=10000 createdDate="2024-01-18 20:55:49.041" partyTypeId="PERSON" preferredCurrencyUomId="USD" statusId="PARTY_ENABLED">`
`<Person firstName="Mark" lastName="Tailor" partyId="10000"/>`

**Assigning Shipping Address to the order**
`<ContactMech contactMechId="MARK_SHIPPING" contactMechTypeId="POSTAL_ADDRESS" infoString="HotWax Media Inc.     136 S MAIN ST #A200     Salt Lake City, UT, USA"/>`
`<PartyContactMech contactMechId="MARK_SHIPPING" fromDate="2024-02-05 01:47:03.0" partyId="10000"/>`

`<PartyContactMechPurpose contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="SHIPPING_LOCATION" fromDate="2024-02-05 10:49:53.0" partyId="10000"/>`

`<PostalAddress address1="HotWax Media Inc. 136 S MAIN ST #A200” city="Salt Lake City" contactMechId="MARK_SHIPPING" postalCode="84101" countryGeoId=”USA” stateProvinceGeoId=”UT” toName="Nutan Shinde"/> `
`<OrderContactMech contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="WMDEMO1000"/> `


**Adding Phone number**
`<ContactMech contactMechId="MARK_PHONE" contactMechTypeId="TELECOM_NUMBER" infoString=" 877.736.4080"/>`
`<PartyContactMech contactMechId="MARK_PHONE" fromDate="2024-02-05 01:47:03.0" partyId="10000"/>`

`<PartyContactMechPurpose contactMechId="MARK_PHONE" contactMechPurposeTypeId="PHONE_SHIPPING" fromDate="2024-02-05 01:54:53.0" partyId="10000"/>`

`<TelecomNumber areaCode="0734" contactMechId="MARK_PHONE" contactNumber=" 8777364080" countryCode="91" />`

`<OrderContactMech contactMechId="MARK_PHONE" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="WMDEMO1000"/> `

**Adding Email Address**
`<ContactMech contactMechId="MARK_EMAIL" contactMechTypeId="EMAIL_ADDRESS" infoString="[mark.tailor@hotwaxmedia.com](mailto:mark.tailor@hotwaxmedia.com)"/>`
`<OrderContactMech contactMechId="MARK_EMAIL” contactMechPurposeTypeId="PRIMARY_EMAIL" orderId="WMDEMO1000"/> `

**Shipping Method: UPS Ground**

`<OrderItemShipGroup isGift="N" maySplit="N" orderId="WMDEMO1000" shipGroupSeqId="101" shipmentMethodTypeId="GROUND" carrierPartyId=”UPS”/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1000" orderItemSeqId="1" quantity="5.000000" shipGroupSeqId="101"/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1000" orderItemSeqId="2" quantity="15.000000" shipGroupSeqId="101"/>`

`<OrderRole orderId=”WMDEMO1000” partyId=”USD” roleTypeId=”CARRIER”/>`


**Billing Method: Credit Card - Visa 4111 1111 1111 1111**

`<PaymentMethod fromDate="2024-02-05 18:31:06.0" partyId="10000" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD"/> `

`<OrderPaymentPreference createdDate="2024-02-05 16:00:00" orderId="WMDEMO1000" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>`

`<CreditCard cardNumber="4111 1111 1111 1111" cardType="CCT_VISA" companyNameOnCard="HotWax Systems" expireDate="3/2027" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="1000" titleOnCard="Mark.Tailor"/> `

**Billing Address:**

`<PartyContactMechPurpose contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="BILLING_LOCATION" fromDate="2024-02-05 01:54:53.0" partyId="10000"/>`

`<OrderContactMech contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="BILLING_LOCATION" orderId="WMDEMO1000"/> `

**## Activity 2**

    ### Order Id: WMDEMO1001
###     Order Status: Approved
###     Order Items: any two products from catalog.
###     Order Items Status: Approved
###     Customer Name: Mark Tailor
###     Shipping Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT,USA
###     Zip: 84101
###     Phone: 877.736.4080
###     Email Address: mark.tailor@hotwaxmedia.com
###     Shipping Method: UPS Ground
###     Billing Method: Credit Card - Discover
###     Billing Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT, USA
###     Zip: 84101
###     Phone: 877.736.4080

**XML:**
**Creating order in the order_header**
`<OrderHeader orderId="WMDEMO1001"`
`orderTypeId="SALES_ORDER"`
`orderName="DEMO_ORDER"`
`salesChannelEnumId="WEB_SALES_CHANNEL"`
`orderDate="2024-02-04 15:05:00"`
`createdDate="2024-02-04 15:05:00"`
`productStoreId="9000"`
`currencyUom="USD"`
`statusId="ORDER_APPROVED"`
`createdBy="Mark.Tailor"`
`/>`

**Create two items under the given order_id**
`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="1"`
`statusId="ITEM_APPROVED”`
`productId=”100005”`
`quantity=”1”`
`unitPrice=”1000”`
`/>`


`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="2"`
`statusId="ITEM_APPROVED"`
`productId="100006"`
`quantity="1"`
`unitPrice="300"`
`/>`

**Billing Method: Credit Card - Visa 4111 1111 1111 1111**

**/* Already created in 1st Activity**
**<PaymentMethod fromDate="2024-02-05 19:00:06.0" partyId="10000" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD"/> **
***/**

`<OrderPaymentPreference createdDate="2024-02-05 16:00:00" orderId="WMDEMO1001" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>`

**I changed the type of credit card created in Activity - 1**
`<CreditCard cardNumber="4111 1111 1111 1111" cardType="CCT_DISCOVER" companyNameOnCard="HotWax Systems" expireDate="3/2027" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="1000" titleOnCard="Mark.Tailor"/> `


**## Activity 3**

###     Order Id: WMDEMO1001
###     Order Status: Cancelled
###     Order Items: any two products from catalog.
###     Order Items Status: Cancelled
###     Customer Name: Mark Tailor
###     Shipping Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT, USA
###     Zip: 84101
###     Phone: 877.736.4080
###     Email Address: mark.tailor@hotwaxmedia.com
###     Shipping Method: FEDEX Ground
###     Billing Method: COD
###     Billing Address:
###     HotWax Media Inc.
###     136 S MAIN ST #A200
###     Salt Lake City, UT, USA
###     Zip: 84101
###     Phone: 877.736.4080


**Contact Mechanism**
`<OrderContactMech contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="WMDEMO1001"/>`
`<OrderContactMech contactMechId="MARK_PHONE” contactMechPurposeTypeId="PHONE_SHIPPING" orderId="WMDEMO1001"/>`
`<OrderContactMech contactMechId="MARK_EMAIL" contactMechPurposeTypeId="MARK_EMAIL" orderId="WMDEMO1001"/>`


**Shipping Method: FEDEX Ground**

`<OrderItemShipGroup isGift="N" maySplit="N" orderId="WMDEMO1001" shipGroupSeqId="101" shipmentMethodTypeId="GROUND" carrierPartyId=”FEDEX”/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1001" orderItemSeqId="1" quantity="5.000000" shipGroupSeqId="101"/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1001" orderItemSeqId="2" quantity="15.000000" shipGroupSeqId="101"/>`

`<OrderRole orderId=”WMDEMO1001” partyId=”FEDEX” roleTypeId=”CARRIER”/>`



**Billing Method: Credit Card - Visa 4111 1111 1111 1111**

`<PaymentMethod fromDate="2024-02-05 18:31:06.0" partyId="10000" paymentMethodId="1000" paymentMethodTypeId="CASH"/> `

`<OrderPaymentPreference createdDate="2024-02-05 16:00:00" orderId="WMDEMO1001" paymentMethodId="1000" paymentMethodTypeId="CASH" statusId="PAYMENT_AUTHORIZED"/>`

**Canceling the order**

`<OrderHeader orderId="WMDEMO1001"`
`orderTypeId="SALES_ORDER"`
`orderName="DEMO_ORDER"`
`salesChannelEnumId="WEB_SALES_CHANNEL"`
`orderDate="2024-02-04 15:05:00"`
`createdDate="2024-02-04 15:05:00"`
`productStoreId="9000"`
`currencyUom="USD"`
`statusId="ORDER_CANCELLED"`
`createdBy="Mark.Tailor"`
`/>`
`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="1"`
`statusId="ITEM_CANCELLED"`
`productId=”100005”`
`quantity=”1”`
`unitPrice=”300”`
`/>`

`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="2"`
`statusId="ITEM_CANCELLED"`
`productId="100006"`
`quantity="1"`
`unitPrice="1000"`
`/>`


## **Activity 4**

 ###    Order Id: WMDEMO1001
###     Order Status: Completed
###     Order Items: any two products from catalog.
###     Order Items Status: Completed
###     Customer Name: Mark Tailor
###     Shipping Address:
###     HotWax Media Inc.
###     307 W 200 S
###     Suite 4003
###     Salt Lake City, UT
###     Zip: 84101
###     Phone: 888.405.2667
###     Email Address: mark.tailor@hotwaxmedia.com
###     Shipping Method: UPS Ground
###     Billing Method: Credit Card - AMEX
###     Billing Address:
###     HotWax Media Inc.
###     307 W 200 S
###     Suite 4003
###     Salt Lake City, UT
###     Zip: 84101
###     Phone: 888.405.2667
###         OrderShipment:
###         shipmentId: HwmDemo1000

**Completing the order**

`<OrderHeader orderId="WMDEMO1001"`
`orderTypeId="SALES_ORDER"`
`orderName="DEMO_ORDER"`
`salesChannelEnumId="WEB_SALES_CHANNEL"`
`orderDate="2024-02-04 15:05:00"`
`createdDate="2024-02-04 15:05:00"`
`productStoreId="9000"`
`currencyUom="USD"`
`statusId="ORDER_COMPLETED"`
`createdBy="Mark.Tailor"`
`/>`
`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="1"`
`statusId="ITEM_COMPLETED"`
`productId=”100005”`
`quantity=”1”`
`unitPrice=”300”`
`/>`

`<OrderItem orderId="WMDEMO1001"`
`orderItemSeqId="2"`
`statusId="ITEM_COMPLETED"`
`productId="100006"`
`quantity="1"`
`unitPrice="1000"`
`/>`

**Updating Postal Address**
/* Already Created
`<PartyContactMech contactMechId="MARK_SHIPPING" fromDate="2024-02-05 01:47:03.0" partyId="10000"/>`

`<PartyContactMechPurpose contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="SHIPPING_LOCATION" fromDate="2024-02-05 10:49:53.0" partyId="10000"/>`
*/

`<PostalAddress address1="HotWax Media Inc. 307 W 200 S” address2=”Suite 4003” city="Salt Lake City" contactMechId="MARK_SHIPPING" postalCode="84101" countryGeoId=”USA” stateProvinceGeoId=”UT” toName="Nutan Shinde"/> `
`<OrderContactMech contactMechId="MARK_SHIPPING" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="WMDEMO1001"/> `

**Updating Phone number to  888.405.2667**
`<TelecomNumber areaCode="0734" contactMechId="MARK_PHONE" contactNumber=" 8884052667" countryCode="91" />`

`<OrderContactMech contactMechId="MARK_PHONE" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="WMDEMO1001"/>`

**Shipping Method: UPS Ground**
`<OrderItemShipGroup isGift="N" maySplit="N" orderId="WMDEMO1001" shipGroupSeqId="101" shipmentMethodTypeId="GROUND" carrierPartyId=”UPS”/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1001" orderItemSeqId="1" quantity="5.000000" shipGroupSeqId="101"/>`

`<OrderItemShipGroupAssoc orderId="WMDEMO1001" orderItemSeqId="2" quantity="15.000000" shipGroupSeqId="101"/>`

`<OrderRole orderId=”WMDEMO1001” partyId=”UPS” roleTypeId=”CARRIER”/>`

**Billing Method: Credit Card - AMEX**
`<PaymentMethod fromDate="2024-02-05 18:31:06.0" partyId="10000" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD"/> `

`<OrderPaymentPreference createdDate="2024-02-05 16:00:00" orderId="WMDEMO1001" paymentMethodId="1000" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>`

`<CreditCard cardNumber="4111 1111 1111 1111" cardType="CCT_AMERICANEXPRESS" companyNameOnCard="HotWax Systems" expireDate="3/2027" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="1000" titleOnCard="Mark.Tailor"/> `

**Creating Shipment and OrderShipment**
`<Shipment destinationContactMechId="MARK_SHIPPING" destinationTelecomNumberId="MARK_PHONE" estimatedShipCost="14" partyIdTo="10000" primaryOrderId="WMDEMO1000" shipmentId="HWMDEMO1000" shipmentTypeId="SALES_SHIPMENT" statusId="SHIPMENT_INPUT"/>`

`<OrderShipment orderId="WMDEMO1001" orderItemSeqId="1" shipGroupSeqId="101" shipmentId="HWMDEMO1000" shipmentItemSeqId="1001"/>`
`<OrderShipment orderId="WMDEMO1001" orderItemSeqId="2" shipGroupSeqId="101" shipmentId="HWMDEMO1000" shipmentItemSeqId="1001"/>`



*************************************************************************************************************
