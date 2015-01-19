# DISE API Specifications

## Main Entity

### School
```
 - /school/ # list all schools
 - /school/?text=foobar # filter schools
 - /school/<dise_code>/ # info of a single school
```
## Aggregated Entities

### Cluster/Block/District/Assembly/Parliament
```
 - /(cluster|block|district|assembly|parliament)/
 - /(cluster|block|district|assembly|parliament)/?text=foobar&bbox=a.b,c.d # search
 - /(cluster|block|district|assembly|parliament)/<name>/ # get aggregations
 - /(cluster|block|district|assembly|parliament)/<name>/schools/?bbox=a.b,c.d # get schools
```
> FIXME: Cluster/Block names can be duplicate, they are unique combined with Block/District names

### Pincode
```
 - /pincode/
 - /pincode/?text=12345&bbox=a.b,c.d # search
 - /pincode/<code>/ # get aggregations
 - /pincode/<code>/schools/?bbox=a.b,c.d # get schools
```