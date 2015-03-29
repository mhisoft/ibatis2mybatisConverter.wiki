## TypeAlias moved to the config file.

* TypeAlias should be defined in sql-map-config instead of mapper itself.
*   All the type TypeAlias will be extracted tot  seperate _TypeAlias.text file by the converter. 
New header:

The ibatis header:
```
<!DOCTYPE sqlMap PUBLIC "-//ibatis.apache.org//DTD SQL Map 2.0//EN" "http://ibatis.apache.org/dtd/sql-map-2.dtd">
```
is changed to 
```
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
```

The root node `<sqlMap>` is changed to  `<mapper>`


##`<statement>`
Change to use `<select>, <update>, <delete> `by inspecting the SQL inside

## `<select>` useCache by default is true 
set useCache="false" for select <select> 

##parameterMap is still supported
"class" attribute is changed to "type"
`<parameterMap id="addAdminBookmarkMap" class="AdminBookmarkVO">`
changed to 
`<parameterMap id="addAdminBookmarkMap" type="AdminBookmarkVO">`

## parameterClass change to parameterType
`parameterClass="map" changed to parameterType="map"`

## dynamic `<isEqual>, <isNotEqual>, <isGreaterThan>, <isGreaterEqual>,<isLessEqual>`
```
<select id="dynamicGetAccountList" parameterClass="Account" resultMap="account-result" >
  select * from ACCOUNT
    <dynamic prepend="WHERE">
      <isNotNull prepend="AND" property="FirstName">
        ( ACC_FIRST_NAME = #FirstName#
        <isNotNull prepend="OR" property="LastName">
          ACC_LAST_NAME = #LastName#
        </isNotNull>
        )
      </isNotNull>
      <isNotNull prepend="AND" property="EmailAddress">
        ACC_EMAIL like #EmailAddress#
      </isNotNull>
      <isGreaterThan prepend="AND" property="Id" compareValue="0">
        ACC_ID = #Id#
      </isGreaterThan>
    </dynamic>
  order by ACC_LAST_NAME
</select>
```

## dynamic iterate changes to "foreach"
before:
```
<dynamic prepend="IN">
   <iterate property="appAdminIDs" open="(" close=")" conjunction=",">
    #appAdminIDs[]#
  </iterate>
</dynamic>
```
After:
```
IN
<foreach item="item" index="index" collection="appAdminIDs" open="(" separator="," close=")">
    #{item}
</foreach>
```

## "class" attribute in resultMap changed to "type"
new:
```
<resultMap type="AdminQuickCommand" id="adminQuickCommandsResult">
```


## "groupBy" in the resultMap
```
<resultMap id="StudentCustomColResultMap" type="StudentVOX" groupBy="studentID">
 <result property="studentID" column="stud_id" jdbcType="VARCHAR"/>
 result property="studentCustomColumnList" resultMap="Student.StudentCustomColumnMap" />
</resultMap>
```
change to 
```
<resultMap id="StudentCustomColResultMap" type="StudentVOX">
   <id property="studentID" column="stud_id" jdbcType="VARCHAR"/>
   <collection property="studentCustomColumnList" resultMap="Student.StudentCustomColumnMap"/>
</resultMap>
```

## Inline parameters
* `#value#` `is now:` `#{value}`
* `#domainID:VARCHAR#`  is  changed to    `#{domainID,jdbcType=VARCHAR}`

## jdbcType changes
jdbcType="ORACLECURSOR" is now: jdbcType="CURSOR"
and
jdbcType="NUMBER" is now: jdbcType="NUMERIC"


## isEqual 

`<isEqual property="catalogQueryType" compareValue="FILTERED_CATALOG_SEARCH">`
`<include refid="FILTERED_CATALOG_SEARCH"/>`
`</isEqual>`

changeto 

`<if test="catalogQueryType =='FILTERED_CATALOG_SEARCH' ">`
`<include refid="FILTERED_CATALOG_SEARCH"/>`
`</if>`

## To check empty  string
` <if test="title != null and title != ''">`
    `AND title like #{title}`
  `</if>`

##isNotNull 

  `<isNotNull property="qualItemsAndReqThresholdDays">`
to
` <if test="qualItemsAndReqThresholdDays != null">`
            
` <isNull property="qualItemsAndReqThresholdDays">`
to
`<if test="qualItemsAndReqThresholdDays == null">`



##isPropertyAvailable
`<isPropertyAvailable property="displayPriceType" >`
`<![CDATA[ `
`desc`
`]]>`
`</isPropertyAvailable>`

**to **


`<if test="displayPriceType!=null">`
   `<![CDATA[`
    `desc`
   `]]>`
`</if>`


 <if test="_parameter.containsKey('clusterId')"> 



##Procedure

Result map looks like this:
```
<resultMap id="UserResult" type="User">
    <id property="userId" column="userId"/>
    <result property="firstName" column="firstName"/>
    <result property="lastName" column="lastName"/>     
</resultMap>
In your select statement, change the parameter type to java.util.Map.

<select id="getUsers" statementType="CALLABLE" parameterType="java.util.Map"> 
    {call GetUsers(#{users, jdbcType=CURSOR, javaType=java.sql.ResultSet, mode=OUT, resultMap=UserResult})} 
</select>

```
```
<update id="someProcedure" statementType="CALLABLE">
    {call some procedure(
            #{someInParamA, mode=IN},
            #{someInParamB, jdbcType=ARRAY, mode=IN},
            #{someOutParamA, javaType=Boolean, jdbcType=NUMERIC, mode=OUT },
            #{someOutParamB, javaType=Object, jdbcType=ARRAY, jdbcTypeName=SOMEJDBCTYPE, mode=OUT})}
</update>
```
So to get the out parameters, it would look something like this.
```
mapper.getSomeProcedure(someBean);
//out params populated on the object passed to the mapper :)
String outA = bean.getSomeOutParamA();
```