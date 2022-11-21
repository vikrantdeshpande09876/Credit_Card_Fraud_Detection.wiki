### The raw text file

We have `28` columns, but here's my take on the notable columns:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/HP/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/HP/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{color:white;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#44546A;
	mso-pattern:black none;
	white-space:normal;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



Column | Data-Type | Description
-- | -- | --
accountNumber | Integer | Account-Number   of customer who made the transaction
customerId | Integer |  
creditLimit | Integer | Current   credit-limit of customer who made the transaction
availableMoney | Float | Available   credit for customer
transactionDateTime | String | Timestamp   of transaction
transactionAmount | Float | Amount   for transaction
merchantName | String | Name   of merchant (POS)
acqCountry | String | Country   where credit card was acquired
merchantCountryCode | String | Country   code for merchant (POS)
posEntryMode | Float | 2-digit   code for info on how card was entered   (https://help.globalmerchantportal.com/en/code-glossary/pos-entry-modes)
posConditionCode | Float | 2-digit   code to identifies mode of initiation of the transactions.
merchantCategoryCode | String | General   category (fast food, entertainment, etc.)
currentExpDate | String | Card   expiry date
accountOpenDate | String | Account   opened (Start) date
dateOfLastAddressChange | String | Last   updated date of address
cardCVV | Integer | Expected   CVV available on credit-card
enteredCVV | Integer | Entered   CVV at POS
cardLast4Digits | Integer | Last   4 digits of Credit Card
transactionType | String | Purchase,   Reversal, Address Verification, etc.
currentBalance | Float | CreditLimit   - AvailableMoney
merchantCity | Float | City   for POS
merchantState | Float | State   for POS
merchantZip | Float | Zipcode   for POS
cardPresent | Boolean | True/False   for card presented in-person
posOnPremises | Float | POS   on premise of store
isFraud | Boolean | Target-Label   for transaction being marked as Fraud



</body>

</html>
