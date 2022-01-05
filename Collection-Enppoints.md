## Reminder List
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection
* Method: GET
* Query:
{recollection: 'credit_bureau||reminder||internal_repossession||external_repossession||all', 'sector': 'informal|formal', 'businessType': 1, salesCategory: 1}
* Response
```
{
    "status": "success",
    "data": [
        {
            "current_page": 1,
            "data": [
                {
                    "id": 2113,
                    "order_number": "AT60B78BF90A",
                    "order_date": "2021-06-02",
                    "customer_id": 22746,
                    "product_id": 118,
                    "product_price": 103778.3,
                    "down_payment": 41500,
                    "repayment": 62278.3,
                    "repayment_duration_id": 2,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 75,
                    "branch_id": 4,
                    "created_at": "2021-06-02 13:47:37",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 462,
                    "sales_category_id": 2,
                    "down_payment_rate_id": 10,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 19504,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-06-16",
                            "actual_payment_date": "2021-06-08",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-06-08 16:27:26"
                        },
                        {
                            "id": 19505,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-06-30",
                            "actual_payment_date": "2021-06-15",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-06-15 14:44:43"
                        },
                        {
                            "id": 19506,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-07-14",
                            "actual_payment_date": "2021-06-24",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-06-24 12:19:22"
                        },
                        {
                            "id": 19507,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-07-28",
                            "actual_payment_date": "2021-06-30",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-06-30 13:43:35"
                        },
                        {
                            "id": 19508,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-08-11",
                            "actual_payment_date": "2021-07-07",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-07 16:33:08"
                        },
                        {
                            "id": 19509,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-08-25",
                            "actual_payment_date": "2021-07-14",
                            "expected_amount": 5100,
                            "actual_amount": 7000,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-14 13:51:06"
                        },
                        {
                            "id": 19510,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-09-08",
                            "actual_payment_date": "2021-07-28",
                            "expected_amount": 5100,
                            "actual_amount": 2800,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-28 12:12:51"
                        },
                        {
                            "id": 19511,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-09-22",
                            "actual_payment_date": "2021-07-28",
                            "expected_amount": 5100,
                            "actual_amount": 2800,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-28 12:12:58"
                        },
                        {
                            "id": 19512,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-10-06",
                            "actual_payment_date": "2021-07-28",
                            "expected_amount": 5100,
                            "actual_amount": 2800,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-28 12:13:07"
                        },
                        {
                            "id": 19513,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-10-20",
                            "actual_payment_date": "2021-07-28",
                            "expected_amount": 5100,
                            "actual_amount": 2800,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-28 12:13:18"
                        },
                        {
                            "id": 19514,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-11-03",
                            "actual_payment_date": "2021-07-28",
                            "expected_amount": 5100,
                            "actual_amount": 2900,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-07-28 13:20:46"
                        },
                        {
                            "id": 19515,
                            "new_order_id": 2113,
                            "expected_payment_date": "2021-11-17",
                            "actual_payment_date": null,
                            "expected_amount": 5100,
                            "actual_amount": 0,
                            "created_at": "2021-06-02 13:47:37",
                            "updated_at": "2021-06-02 13:47:37"
                        }
                    ]
                },
                {
                    "id": 2130,
                    "order_number": "AT60B895897C",
                    "order_date": "2021-06-03",
                    "customer_id": 25678,
                    "product_id": 12,
                    "product_price": 92427.55,
                    "down_payment": 36900,
                    "repayment": 55527.6,
                    "repayment_duration_id": 2,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 320,
                    "branch_id": 13,
                    "created_at": "2021-06-03 08:40:41",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 369,
                    "sales_category_id": 5,
                    "down_payment_rate_id": 10,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 19681,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-06-17",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 09:36:20"
                        },
                        {
                            "id": 19682,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-07-01",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 09:36:27"
                        },
                        {
                            "id": 19683,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-07-15",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 09:36:40"
                        },
                        {
                            "id": 19684,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-07-29",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 09:36:53"
                        },
                        {
                            "id": 19685,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-08-12",
                            "actual_payment_date": "2021-06-03",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 09:37:03"
                        },
                        {
                            "id": 19686,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-08-26",
                            "actual_payment_date": "2021-07-02",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-07-02 15:24:57"
                        },
                        {
                            "id": 19687,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-09-09",
                            "actual_payment_date": "2021-07-02",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-07-02 15:25:13"
                        },
                        {
                            "id": 19688,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-09-23",
                            "actual_payment_date": "2021-07-02",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-07-02 15:25:21"
                        },
                        {
                            "id": 19689,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-10-07",
                            "actual_payment_date": "2021-07-02",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-07-02 15:25:47"
                        },
                        {
                            "id": 19690,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-10-21",
                            "actual_payment_date": "2021-08-06",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-08-06 16:55:19"
                        },
                        {
                            "id": 19691,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-11-04",
                            "actual_payment_date": "2021-08-06",
                            "expected_amount": 4600,
                            "actual_amount": 4600,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-08-06 16:55:27"
                        },
                        {
                            "id": 19692,
                            "new_order_id": 2130,
                            "expected_payment_date": "2021-11-18",
                            "actual_payment_date": null,
                            "expected_amount": 4600,
                            "actual_amount": 0,
                            "created_at": "2021-06-03 08:40:41",
                            "updated_at": "2021-06-03 08:40:41"
                        }
                    ]
                },
                {
                    "id": 2822,
                    "order_number": "AT60E56E81B7",
                    "order_date": "2021-07-07",
                    "customer_id": 26362,
                    "product_id": 267,
                    "product_price": 66482.98,
                    "down_payment": 26500,
                    "repayment": 39983,
                    "repayment_duration_id": 2,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 320,
                    "branch_id": 13,
                    "created_at": "2021-07-07 09:06:09",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 369,
                    "sales_category_id": 5,
                    "down_payment_rate_id": 10,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 26713,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-07-21",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:19:58"
                        },
                        {
                            "id": 26714,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-08-04",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:08"
                        },
                        {
                            "id": 26715,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-08-18",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:16"
                        },
                        {
                            "id": 26716,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-09-01",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:24"
                        },
                        {
                            "id": 26717,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-09-15",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:31"
                        },
                        {
                            "id": 26718,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-09-29",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:42"
                        },
                        {
                            "id": 26719,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-10-13",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:20:54"
                        },
                        {
                            "id": 26720,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-10-27",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 3300,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:21:10"
                        },
                        {
                            "id": 26721,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-11-10",
                            "actual_payment_date": "2021-07-24",
                            "expected_amount": 3300,
                            "actual_amount": 1600,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-24 11:21:48"
                        },
                        {
                            "id": 26722,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-11-24",
                            "actual_payment_date": null,
                            "expected_amount": 3300,
                            "actual_amount": 0,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-07 09:06:09"
                        },
                        {
                            "id": 26723,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-12-08",
                            "actual_payment_date": null,
                            "expected_amount": 3300,
                            "actual_amount": 0,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-07 09:06:09"
                        },
                        {
                            "id": 26724,
                            "new_order_id": 2822,
                            "expected_payment_date": "2021-12-22",
                            "actual_payment_date": null,
                            "expected_amount": 3300,
                            "actual_amount": 0,
                            "created_at": "2021-07-07 09:06:09",
                            "updated_at": "2021-07-07 09:06:09"
                        }
                    ]
                },
                {
                    "id": 3879,
                    "order_number": "AT6155AB655A",
                    "order_date": "2021-09-30",
                    "customer_id": 2,
                    "product_id": 263,
                    "product_price": 146900,
                    "down_payment": 88000,
                    "repayment": 58731.12000000001,
                    "repayment_duration_id": 1,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 636,
                    "branch_id": 12,
                    "created_at": "2021-09-30 12:19:49",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 379,
                    "sales_category_id": 1,
                    "down_payment_rate_id": 4,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36655,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-10-14",
                            "actual_payment_date": "2021-10-04",
                            "expected_amount": 9700,
                            "actual_amount": 9700,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-10-04 13:41:01"
                        },
                        {
                            "id": 36656,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-10-28",
                            "actual_payment_date": "2021-10-04",
                            "expected_amount": 9700,
                            "actual_amount": 9700,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-10-04 21:45:49"
                        },
                        {
                            "id": 36657,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-11-11",
                            "actual_payment_date": "2021-10-04",
                            "expected_amount": 9700,
                            "actual_amount": 9700,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-10-04 21:46:44"
                        },
                        {
                            "id": 36658,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-11-25",
                            "actual_payment_date": null,
                            "expected_amount": 9700,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-09-30 12:19:49"
                        },
                        {
                            "id": 36659,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-12-09",
                            "actual_payment_date": null,
                            "expected_amount": 9700,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-09-30 12:19:49"
                        },
                        {
                            "id": 36660,
                            "new_order_id": 3879,
                            "expected_payment_date": "2021-12-23",
                            "actual_payment_date": null,
                            "expected_amount": 9700,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:19:49",
                            "updated_at": "2021-09-30 12:19:49"
                        }
                    ]
                },
                {
                    "id": 3881,
                    "order_number": "AT6155AD6A56",
                    "order_date": "2021-09-30",
                    "customer_id": 4330,
                    "product_id": 386,
                    "product_price": 85900,
                    "down_payment": 51500,
                    "repayment": 34354.32,
                    "repayment_duration_id": 2,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 638,
                    "branch_id": 12,
                    "created_at": "2021-09-30 12:28:26",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 543,
                    "sales_category_id": 1,
                    "down_payment_rate_id": 4,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36673,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-10-14",
                            "actual_payment_date": "2021-09-22",
                            "expected_amount": 2800,
                            "actual_amount": 2800,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:29:58"
                        },
                        {
                            "id": 36674,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-10-28",
                            "actual_payment_date": "2021-09-30",
                            "expected_amount": 2800,
                            "actual_amount": 2800,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:30:41"
                        },
                        {
                            "id": 36675,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-11-11",
                            "actual_payment_date": "2021-09-30",
                            "expected_amount": 2800,
                            "actual_amount": 2800,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:31:38"
                        },
                        {
                            "id": 36676,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-11-25",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36677,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-12-09",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36678,
                            "new_order_id": 3881,
                            "expected_payment_date": "2021-12-23",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36679,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-01-06",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36680,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-01-20",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36681,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-02-03",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36682,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-02-17",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36683,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-03-03",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        },
                        {
                            "id": 36684,
                            "new_order_id": 3881,
                            "expected_payment_date": "2022-03-17",
                            "actual_payment_date": null,
                            "expected_amount": 2800,
                            "actual_amount": 0,
                            "created_at": "2021-09-30 12:28:26",
                            "updated_at": "2021-09-30 12:28:26"
                        }
                    ]
                },
                {
                    "id": 3892,
                    "order_number": "AT615D55B184",
                    "order_date": "2021-10-06",
                    "customer_id": 71,
                    "product_id": 474,
                    "product_price": 865600,
                    "down_payment": 173100,
                    "repayment": 692428.8,
                    "repayment_duration_id": 2,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 638,
                    "branch_id": 12,
                    "created_at": "2021-10-06 07:52:17",
                    "updated_at": "2021-10-08 09:54:42",
                    "serial_number": null,
                    "owner_id": 197,
                    "sales_category_id": 1,
                    "down_payment_rate_id": 2,
                    "payment_gateway_id": null,
                    "order_type_id": 1,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36776,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-10-20",
                            "actual_payment_date": "2021-10-06",
                            "expected_amount": 57700,
                            "actual_amount": 57700,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:42"
                        },
                        {
                            "id": 36777,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-11-03",
                            "actual_payment_date": "2021-10-06",
                            "expected_amount": 57700,
                            "actual_amount": 57700,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:59"
                        },
                        {
                            "id": 36778,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-11-17",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36779,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-12-01",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36780,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-12-15",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36781,
                            "new_order_id": 3892,
                            "expected_payment_date": "2021-12-29",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36782,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-01-12",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36783,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-01-26",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36784,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-02-09",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36785,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-02-23",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36786,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-03-09",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        },
                        {
                            "id": 36787,
                            "new_order_id": 3892,
                            "expected_payment_date": "2022-03-23",
                            "actual_payment_date": null,
                            "expected_amount": 57700,
                            "actual_amount": 0,
                            "created_at": "2021-10-06 07:52:17",
                            "updated_at": "2021-10-06 07:52:17"
                        }
                    ]
                },
                {
                    "id": 3893,
                    "order_number": "AT618B87C254",
                    "order_date": "2021-11-10",
                    "customer_id": 6001,
                    "product_id": 503,
                    "product_price": 49800,
                    "down_payment": 9900,
                    "repayment": 39778.94,
                    "repayment_duration_id": 1,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 640,
                    "branch_id": 5,
                    "created_at": "2021-11-10 08:50:10",
                    "updated_at": "2021-11-10 08:50:10",
                    "serial_number": null,
                    "owner_id": 2,
                    "sales_category_id": 1,
                    "down_payment_rate_id": null,
                    "payment_gateway_id": null,
                    "order_type_id": null,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36788,
                            "new_order_id": 3893,
                            "expected_payment_date": "2021-11-24",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        },
                        {
                            "id": 36789,
                            "new_order_id": 3893,
                            "expected_payment_date": "2021-12-08",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        },
                        {
                            "id": 36790,
                            "new_order_id": 3893,
                            "expected_payment_date": "2021-12-22",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        },
                        {
                            "id": 36791,
                            "new_order_id": 3893,
                            "expected_payment_date": "2022-01-05",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        },
                        {
                            "id": 36792,
                            "new_order_id": 3893,
                            "expected_payment_date": "2022-01-19",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        },
                        {
                            "id": 36793,
                            "new_order_id": 3893,
                            "expected_payment_date": "2022-02-02",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:50:10",
                            "updated_at": "2021-11-10 08:50:10"
                        }
                    ]
                },
                {
                    "id": 3894,
                    "order_number": "AT618B87F979",
                    "order_date": "2021-11-10",
                    "customer_id": 6001,
                    "product_id": 503,
                    "product_price": 49800,
                    "down_payment": 9900,
                    "repayment": 39778.94,
                    "repayment_duration_id": 1,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 640,
                    "branch_id": 5,
                    "created_at": "2021-11-10 08:51:05",
                    "updated_at": "2021-11-10 08:51:05",
                    "serial_number": null,
                    "owner_id": 2,
                    "sales_category_id": 1,
                    "down_payment_rate_id": null,
                    "payment_gateway_id": null,
                    "order_type_id": null,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36794,
                            "new_order_id": 3894,
                            "expected_payment_date": "2021-11-24",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        },
                        {
                            "id": 36795,
                            "new_order_id": 3894,
                            "expected_payment_date": "2021-12-08",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        },
                        {
                            "id": 36796,
                            "new_order_id": 3894,
                            "expected_payment_date": "2021-12-22",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        },
                        {
                            "id": 36797,
                            "new_order_id": 3894,
                            "expected_payment_date": "2022-01-05",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        },
                        {
                            "id": 36798,
                            "new_order_id": 3894,
                            "expected_payment_date": "2022-01-19",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        },
                        {
                            "id": 36799,
                            "new_order_id": 3894,
                            "expected_payment_date": "2022-02-02",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:51:05",
                            "updated_at": "2021-11-10 08:51:05"
                        }
                    ]
                },
                {
                    "id": 3895,
                    "order_number": "AT618B898D80",
                    "order_date": "2021-11-10",
                    "customer_id": 6001,
                    "product_id": 503,
                    "product_price": 49800,
                    "down_payment": 9900,
                    "repayment": 39778.94,
                    "repayment_duration_id": 1,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 640,
                    "branch_id": 5,
                    "created_at": "2021-11-10 08:57:49",
                    "updated_at": "2021-11-10 08:57:49",
                    "serial_number": null,
                    "owner_id": 2,
                    "sales_category_id": 1,
                    "down_payment_rate_id": null,
                    "payment_gateway_id": null,
                    "order_type_id": null,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36800,
                            "new_order_id": 3895,
                            "expected_payment_date": "2021-11-24",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        },
                        {
                            "id": 36801,
                            "new_order_id": 3895,
                            "expected_payment_date": "2021-12-08",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        },
                        {
                            "id": 36802,
                            "new_order_id": 3895,
                            "expected_payment_date": "2021-12-22",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        },
                        {
                            "id": 36803,
                            "new_order_id": 3895,
                            "expected_payment_date": "2022-01-05",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        },
                        {
                            "id": 36804,
                            "new_order_id": 3895,
                            "expected_payment_date": "2022-01-19",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        },
                        {
                            "id": 36805,
                            "new_order_id": 3895,
                            "expected_payment_date": "2022-02-02",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 08:57:49",
                            "updated_at": "2021-11-10 08:57:49"
                        }
                    ]
                },
                {
                    "id": 3896,
                    "order_number": "AT618B99D9F1",
                    "order_date": "2021-11-10",
                    "customer_id": 6001,
                    "product_id": 503,
                    "product_price": 49800,
                    "down_payment": 9900,
                    "repayment": 39778.94,
                    "repayment_duration_id": 1,
                    "repayment_cycle_id": 1,
                    "business_type_id": 1,
                    "status_id": 3,
                    "user_id": 640,
                    "branch_id": 5,
                    "created_at": "2021-11-10 10:07:21",
                    "updated_at": "2021-11-10 10:07:21",
                    "serial_number": null,
                    "owner_id": 2,
                    "sales_category_id": 1,
                    "down_payment_rate_id": null,
                    "payment_gateway_id": null,
                    "order_type_id": null,
                    "discount_id": null,
                    "amortization": [
                        {
                            "id": 36806,
                            "new_order_id": 3896,
                            "expected_payment_date": "2021-11-24",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        },
                        {
                            "id": 36807,
                            "new_order_id": 3896,
                            "expected_payment_date": "2021-12-08",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        },
                        {
                            "id": 36808,
                            "new_order_id": 3896,
                            "expected_payment_date": "2021-12-22",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        },
                        {
                            "id": 36809,
                            "new_order_id": 3896,
                            "expected_payment_date": "2022-01-05",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        },
                        {
                            "id": 36810,
                            "new_order_id": 3896,
                            "expected_payment_date": "2022-01-19",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        },
                        {
                            "id": 36811,
                            "new_order_id": 3896,
                            "expected_payment_date": "2022-02-02",
                            "actual_payment_date": null,
                            "expected_amount": 6600,
                            "actual_amount": 0,
                            "created_at": "2021-11-10 10:07:22",
                            "updated_at": "2021-11-10 10:07:22"
                        }
                    ]
                }
            ],
            "first_page_url": "http://localhost:7070/api/recollection?page=1",
            "from": 1,
            "last_page": 3,
            "last_page_url": "http://localhost:7070/api/recollection?page=3",
            "next_page_url": "http://localhost:7070/api/recollection?page=2",
            "path": "http://localhost:7070/api/recollection",
            "per_page": 10,
            "prev_page_url": null,
            "to": 10,
            "total": 22
        }
    ],
    "message": "Orders retrieved successfully"
}
```
## Add Feedback
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection/feedback
* Method: POST
* Body
  {
    "data": {
        "item_repossesed": "yes",
        "date_repossession": "2021-12-13",
        "no_of_items_taken": "20"
    },
    "new_order_id": "2001",
    "feedback": "he won't pay oooo",
    "follow_up_date": "2021-12-13"
}
* Response
```
{
    "status": "success",
    "data": [
        {
            "data": {
                "item_repossesed": "yes",
                "date_repossession": "2021-12-13",
                "no_of_items_taken": "20"
            },
            "creator_id": 640,
            "feedback": "he won't pay oooo",
            "follow_up_date": "2021-12-13",
            "general_feedback_able_id": 2001,
            "general_feedback_able_type": "App\\NewOrder",
            "updated_at": "2021-12-17 14:46:18",
            "created_at": "2021-12-17 14:46:18",
            "id": 5
        }
    ],
    "message": "Order feedback created"
}
```

## Recollection Feedback
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection/feedback/{new_order_id}
* Method: GET
* Response
```
{
    "status": "success",
    "data": {
        "data": {
            "id": 2001,
            "order_number": "AT60B0AD7BCF",
            "product_id": 12,
            "product": {
                "id": 12,
                "name": "His 100l single door fridge",
                "brand": "Polystar",
                "category": "Freezers",
                "retail_price": "65000",
                "img_url": null,
                "feature": "",
                "product_type": "Lifestyle",
                "is_active": 1,
                "user": "Admin",
                "inventories": {},
                "created_at": "2021-02-12 15:17:33"
            },
            "product_name": "His 100l single door fridge",
            "serial_number": null,
            "repayment_duration": "six_months",
            "repayment_cycle": "bi_monthly",
            "customer_id": 25525,
            "customer_name": "Elizabeth Abassi",
            "customer_phone": "08023404572",
            "customer_email": "abosede1@gmail.com",
            "business_type": "Altara Credit Products",
            "status": "Active",
            "branch": "Lifestyle Iwo-Road",
            "product_price": 98671.1,
            "down_payment": 19700,
            "repayment": 78971.1,
            "discount": [],
            "single_repayment": 6500,
            "custom_date": null,
            "amortization": [
                {
                    "id": 18373,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-06-11",
                    "actual_payment_date": "2021-05-28",
                    "expected_amount": 6500,
                    "actual_amount": 6500,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:46:25"
                },
                {
                    "id": 18374,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-06-25",
                    "actual_payment_date": "2021-06-24",
                    "expected_amount": 6500,
                    "actual_amount": 6500,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-06-24 13:44:02"
                },
                {
                    "id": 18375,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-07-09",
                    "actual_payment_date": "2021-07-12",
                    "expected_amount": 6500,
                    "actual_amount": 6500,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-07-12 10:39:45"
                },
                {
                    "id": 18376,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-07-23",
                    "actual_payment_date": "2021-07-23",
                    "expected_amount": 6500,
                    "actual_amount": 6500,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-07-23 08:39:15"
                },
                {
                    "id": 18377,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-08-06",
                    "actual_payment_date": "2021-08-06",
                    "expected_amount": 6500,
                    "actual_amount": 6500,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-08-06 09:37:42"
                },
                {
                    "id": 18378,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-08-20",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18379,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-09-03",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18380,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-09-17",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18381,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-10-01",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18382,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-10-15",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18383,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-10-29",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                },
                {
                    "id": 18384,
                    "new_order_id": 2001,
                    "expected_payment_date": "2021-11-12",
                    "actual_payment_date": null,
                    "expected_amount": 6500,
                    "actual_amount": 0,
                    "created_at": "2021-05-28 08:44:43",
                    "updated_at": "2021-05-28 08:44:43"
                }
            ],
            "notifications": [],
            "order_payment_method": null,
            "customer": {
                "id": 25525,
                "employee_name": "Akintayo Khadijah Omobolanle",
                "user_id": 577,
                "managed_by": null,
                "employee_id": "AC/C/551/20",
                "date_of_registration": "2021-05-26",
                "branch_id": 11,
                "first_name": "Elizabeth",
                "middle_name": "Abosede",
                "last_name": "Abassi",
                "add_nbstop": "Semi-nbio",
                "add_street": "Odinjo Street",
                "area_address": "Muslim",
                "add_houseno": "Nil",
                "add_addinfo_description": null,
                "city": "Ibadan",
                "state": "Oyo",
                "telephone": "08023404572",
                "email": "abosede1@gmail.com",
                "gender": "female",
                "date_of_birth": "1993-06-03",
                "civil_status": "married",
                "occupation": "Chemist",
                "year_together": 6,
                "type_of_home": "rented",
                "no_of_rooms": "two room",
                "duration_of_residence": 5,
                "people_in_household": 4,
                "number_of_work": 2,
                "depend_on_you": 2,
                "number_of_children": "2",
                "level_of_education": "polytechnic",
                "visit_hour_from": "08:00",
                "visit_hour_to": "18:00",
                "loan_from_institution": "no",
                "loan_amount": null,
                "did_you_pay_back": null,
                "employment_status": "informal(business)",
                "working_individual_Phone_number": "08023404572",
                "name_of_company_or_business": "Tolulope medicine store",
                "cadd_nbstop": "GF filling station",
                "cadd_addinfo": null,
                "company_city": "Ibadan",
                "company_state": "Oyo",
                "company_telno": "08023404572",
                "receive_income_means": null,
                "post_in_company": null,
                "days_of_work": "Monday Tuesday Wednesday Thursday Friday sunday monday tuesday wednesday thursday friday saturday",
                "market_name": "Medicine",
                "bank_account": "Yes",
                "monthly_gains": "70000",
                "years_of_existence_or_work_duration": "between 4 - 9 years",
                "comp_street_name": "Akintayo street",
                "comp_house_no": "Nil",
                "comp_area": "Muslim",
                "current_sal_or_business_income": "70000",
                "payment_period": null,
                "cvisit_hour_from": "09:00",
                "cvisit_hour_to": "18:00",
                "nextofkin_first_name": "Richard",
                "nextofkin_middle_name": null,
                "nextofkin_last_name": "Kolawole",
                "nextofkin_relationship": "spouse",
                "nextofkin_gender": "male",
                "nextofkin_telno": "07086632911",
                "nextofkin_work_duration": "between 4 - 9 years",
                "work_guarantor_first_name": "Ajayi",
                "work_guarantor_middle_name": null,
                "work_guarantor_last_name": "Adewale",
                "work_guarantor_relationship": "neighbouring worker",
                "guaadd_nbstop": "Semi-nbio",
                "guaadd_street": "Ifelodun street",
                "guaadd_houseno": "Nil",
                "guaadd_addinfo": null,
                "gua_area": "Muslim",
                "work_guarantor_city": "Ibadan",
                "work_guarantor_state": "Oyo",
                "work_guarantor_gender": "female",
                "work_guarantor_telno": "09041722061",
                "work_guarantor_work_duration": "between 4 - 9 years",
                "personal_guarantor_first_name": "Richard",
                "personal_guarantor_middle_name": null,
                "personal_guarantor_last_name": "Kolawole",
                "personal_guarantor_relationship": "family",
                "personal_guarantor_city": "Ibadan",
                "personal_guarantor_state": "Oyo",
                "pguaadd_nbstop": "Semi-nbio",
                "pguaadd_street": "Odinjo Street",
                "pguaadd_houseno": "Nil",
                "pguaadd_addinfo": null,
                "pgua_area": "Muslim",
                "personal_guarantor_gender": "male",
                "personal_guarantor_telno": "07086632911",
                "personal_guarantor_work_duration": "between 4 - 9 years",
                "what_product_do_you_need": "Hisense 100l fridge",
                "what_do_you_need_it_for": "Business purpose",
                "created_at": "2021-05-26 12:38:02",
                "updated_at": "2021-05-26 12:38:02",
                "reg_id": null
            },
            "order_date": "2021-05-28",
            "owner": "Akintayo Khadijah Omobolanle",
            "sales_type": {
                "id": 1,
                "name": "new sales",
                "created_at": null,
                "updated_at": null
            },
            "branch_id": 11,
            "owner_id": 577,
            "down_payment_rate": "twenty plus two",
            "payment_gateway": null,
            "order_type": "Altara Credit",
            "renewal_prompters": null,
            "last_renewal_prompter_activity": null,
            "order_discount": null,
            "general_feedbacks": [
                {
                    "id": 1,
                    "creator_id": 640,
                    "data": {
                        "item_repossesed": "yes",
                        "date_repossession": "2021-12-13",
                        "no_of_items_taken": "20"
                    },
                    "feedback": "he won't pay oooo",
                    "follow_up_date": "2021-12-13",
                    "general_feedback_able_id": 2001,
                    "general_feedback_able_type": "App\\NewOrder",
                    "created_at": "2021-12-13 06:17:52",
                    "updated_at": "2021-12-13 06:17:52"
                },
                {
                    "id": 2,
                    "creator_id": 640,
                    "data": {
                        "item_repossesed": "yes",
                        "date_repossession": "2021-12-13",
                        "no_of_items_taken": "20"
                    },
                    "feedback": "he won't pay oooo",
                    "follow_up_date": "2021-12-13",
                    "general_feedback_able_id": 2001,
                    "general_feedback_able_type": "App\\NewOrder",
                    "created_at": "2021-12-13 06:23:10",
                    "updated_at": "2021-12-13 06:23:10"
                },
                {
                    "id": 3,
                    "creator_id": 640,
                    "data": {
                        "item_repossesed": "yes",
                        "date_repossession": "2021-12-13",
                        "no_of_items_taken": "20"
                    },
                    "feedback": "he won't pay oooo",
                    "follow_up_date": "2021-12-13",
                    "general_feedback_able_id": 2001,
                    "general_feedback_able_type": "App\\NewOrder",
                    "created_at": "2021-12-13 08:36:51",
                    "updated_at": "2021-12-13 08:36:51"
                },
                {
                    "id": 4,
                    "creator_id": 640,
                    "data": {
                        "item_repossesed": "yes",
                        "date_repossession": "2021-12-13",
                        "no_of_items_taken": "20"
                    },
                    "feedback": "he won't pay oooo",
                    "follow_up_date": "2021-12-13",
                    "general_feedback_able_id": 2001,
                    "general_feedback_able_type": "App\\NewOrder",
                    "created_at": "2021-12-13 08:37:50",
                    "updated_at": "2021-12-13 08:37:50"
                }
            ]
        }
    },
    "message": "Order retrieved successfully"
}
```

## Regenerate Collection List
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection/regenerate/list
* Method: GET
* Response
```
{
    "status": "success",
    "data": [],
    "message": "Collection list has been successfully generated"
}
```
## Get All Collection Reasons 
***
* Endpoint: https://altara-test.herokuapp.com/api/general/reasons/recollection
* Method: GET
* Response
```
{
    "status": "success",
    "data": {
    "status": "success",
    "data": {
        "data": [
            {
                "id": 1,
                "reason": "Called Customer - line unreachable",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 2,
                "reason": "Called Customer - not picking calls/avoiding calls",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 3,
                "reason": "Called Customer - reachable",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 4,
                "reason": "Visited Customer - found",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 5,
                "reason": "Visited Customer - wrong/false location",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 6,
                "reason": "Visited Customer - relocated",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 7,
                "reason": "Visited Customer - absconded",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 8,
                "reason": "Called Guarantor - line unreachable",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 9,
                "reason": "Called Guarantor - reachable",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 10,
                "reason": "Called Guarantor -  denying customer/ avoiding calls/not picking",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 11,
                "reason": "Customer Restarted Payment",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 12,
                "reason": "Completed Payment",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 13,
                "reason": "Product Repossessed",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 14,
                "reason": "Customers Product Taken",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 15,
                "reason": "Customer Promised to pay end of month",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 16,
                "reason": "Guarantor promised to make payment",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            },
            {
                "id": 17,
                "reason": "Customer is Deceased",
                "reason_type": "recollection",
                "status": 1,
                "created_at": "2021-12-23 11:30:15",
                "updated_at": "2021-12-23 11:30:15"
            }
        ]
    },
    "message": "Reasons of type recollection fetched"
}
```
## Create Feedback 
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection/feedback
* Method: POST
* Body: 
   {
    "data": {
        "item_repossesed": "yes",
        "date_repossession": "2021-12-13",
        "no_of_items_taken": "20"
    },
    "reason_id": 1,
    "new_order_id": "2001",
    "feedback": "he won't pay oooo",
    "follow_up_date": "2021-12-13"
}
* Response
```
{
    "status": "success",
    "data": {
    "status": "success",
    "data": {
    "status": "success",
    "data": [
        {
            "reason": "Called Customer - line unreachable",
            "created_by": "Taofeek",
            "others": {
                "item_repossesed": "yes",
                "date_repossession": "2021-12-13",
                "no_of_items_taken": "20"
            },
            "feedback": "he won't pay oooo",
            "follow_up_date": "2021-12-13",
            "new_order_id": 2001,
            "created_at": "2021-12-23 12:12:05"
        }
    ],
    "message": "Order feedback created"
},
  
```

## Export Collection List 
***
* Endpoint: https://altara-test.herokuapp.com/api/recollection/export/list
* Method: GET
* Query:
{recollection: 'credit_bureau||reminder||internal_repossession||external_repossession||all', 'sector': 'informal|formal', 'businessType': 1, salesCategory: 1}
* Response:
```
"ORDER ID","Phone","Email","Full Name","Showroom","Date Purchased","Amount Owed","Amount Paid"
"AT60DC2B8E5D","xxxxx","Not Available","Muisbau asamu","Owode","2021-06-30","800","50000"
"AT60DF00EEA4","xxxxx","olalere@gmail.com","Olalere mathew","Dugbe","2021-07-02","10800","70400"
"AT6110F5BFAA","xxxx","Not Available","Abdulazeez Adeyemi","Yoruba","2021-02-18","12800","34200"
```
