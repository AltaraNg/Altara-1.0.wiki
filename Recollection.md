## Get all Orders that are due for renewals
***
* Endpoint: /api/renewal/prompters
* Method: GET
*possible recollection => ["reminder", "credit_bureau", "internal_repossession", "external_repossession", null]
* Query:
```
{recollection: null}
```
* Response:
```

```


## Get all Orders that are due for renewals and has a status 
***
* Endpoint: /api/renewal/prompters
* Method: GET
* QUERY
```
{ filterOrderByBranch: true,  renewalPrompterStatus: interested }
```
* Response:
```
  
```

