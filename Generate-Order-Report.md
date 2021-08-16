## Generate Order Report
***
* Endpoint: https://altara-test.herokuapp.com/api/order/reports
* Method: GET
* Query:
<table style="width:100%">
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>businessType</td>
    <td>integer</td>
    <td>Send the business type category id to filter orders</td>
  </tr>
  <tr>
    <td>sector</td>
    <td>string</td>
    <td>send "formal" or "informal" as values to filter orders</td>
  </tr>
  <tr>
    <td>date</td>
    <td>string</td>
    <td>Pass date in the format  "2021-01-29" to filter orders by  order_date</td>
  </tr>
  <tr>
    <td>salesCategory</td>
    <td>integer</td>
    <td>Pass Sales categories ID filter orders</td>
  </tr>
</table>

```
{
"businessType" : "business_type_id",
"sector" : "formal" or "informal",
"salesCategory" : "sales_category_id",
"date" : "2021-01-29",
}
```
* Response:
```
   {
    "status": "success",
    "data": {
        "0": {
            "current_page": 1,
            "data": [
            ]
        },
        "meta": {
            "groupedDataByBranch": {
                "Dugbe": {
                    "branch_id": 3,
                    "branch_name": "Dugbe",
                    "avg_price_of_prod_per_showroom": "13,682,905.85",
                    "total_potential_revenue_sold_per_showroom": "3,735,433,296.00",
                    "number_of_sales": 273,
                    "percentage_of_total_revenues": "99.994",
                    "no_of_altara_pay": 1,
                    "no_of_altara_cash": 272
                },
                "Challenge": {
                    "branch_id": 2,
                    "branch_name": "Challenge",
                    "avg_price_of_prod_per_showroom": "17,559.36",
                    "total_potential_revenue_sold_per_showroom": "35,118.72",
                    "number_of_sales": 2,
                    "percentage_of_total_revenues": "0.001",
                    "no_of_altara_pay": 0,
                    "no_of_altara_cash": 2
                },
                "Ikoyi": {
                    "branch_id": 1,
                    "branch_name": "Ikoyi",
                    "avg_price_of_prod_per_showroom": "43,898.30",
                    "total_potential_revenue_sold_per_showroom": "175,593.20",
                    "number_of_sales": 4,
                    "percentage_of_total_revenues": "0.005",
                    "no_of_altara_pay": 1,
                    "no_of_altara_cash": 3
                }
            },
            "altaraPayVersusAltaraCash": {
                "no_of_sales_altara_cash": 277,
                "no_of_sales_altara_pay": 2,
                "percentage_of_sales_altara_pay": "0.72",
                "percentage_of_sales_altara_cash": "99.28"
            },
            "total_no_sales": 279,
            "total_revenue": "3,735,644,007.92",
            "revenue_per_sale": "13,389,405.05"
        }
    },
    "message": "Orders retrieved successfully"
}
```


## Generate Order Report Export
***
* Endpoint: https://altara-test.herokuapp.com/api/order/reports/export
* Method: GET
* Query:
<table style="width:100%">
  <tr>
    <th>Field</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>businessType</td>
    <td>integer</td>
    <td>Send the business type category id to filter orders</td>
  </tr>
  <tr>
    <td>sector</td>
    <td>string</td>
    <td>send "formal" or "informal" as values to filter orders</td>
  </tr>
  <tr>
    <td>date</td>
    <td>string</td>
    <td>Pass date in the format  "2021-01-29" to filter orders by  order_date</td>
  </tr>
  <tr>
    <td>salesCategory</td>
    <td>integer</td>
    <td>Pass Sales categories ID filter orders</td>
  </tr>
</table>

```
{
"businessType" : "business_type_id",
"sector" : "formal" or "informal",
"salesCategory" : "sales_category_id",
"date" : "2021-01-29",
}
```
* Response:
```
"Showroom","Average Retail Price","Number of Sales","Revenue","% of Total Revenue","Number of AltaraPay Product","Number of AltaraCash Product","% of AltaraPay Sales"
"Dugbe","13,682,905.85","273","3,735,433,296.00","99.994","1","272","10"
"Challenge","17,559.36","2","35,118.72","0.001","","2","10"
"Ikoyi","43,898.30","4","175,593.20","0.005","1","3","10"

```
