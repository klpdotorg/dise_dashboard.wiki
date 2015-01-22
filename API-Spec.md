# DISE API Specifications

## Main Entity

### School
```
 - /school/ # list all schools
 - /school/?text=foobar # filter schools
 - /school/<dise_code>/ # info of a single school
```
## Aggregated Entities

### Cluster/Block/District/Assembly/Parliament/Pincode
```
 - /(cluster|block|district|assembly|parliament|pincode)/
 - /(cluster|block|district|assembly|parliament|pincode)/?text=foobar&bbox=a.b,c.d # search
 - /(cluster|block|district|assembly|parliament|pincode)/<slug>/ # get aggregations
 - /(cluster|block|district|assembly|parliament|pincode)/<slug>/schools/?bbox=a.b,c.d # get schools
