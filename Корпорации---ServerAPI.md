### 1. Иерархия подразделений

**Типы подразделений**
<table>
<tr>
  <td><b>Код</b></td>
  <td><b>Название</b></td>
</tr>
  <td>CORPORATION</td>
  <td>Корпорация</td>
</tr>
<tr>
  <td>JURPERSON</td>
  <td>Юрлицо</td>
</tr>
<tr>
  <td>ORGDEVELOPMENT</td>
  <td>Структурное подразделение</td>
</tr>
</table>

```python
# Параметр token - полученный токен 
iiko.departments(token)    
```
 <details>
  <summary>Структура ответа XSD</summary>

```xml	 
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<xs:schema version="1.0" xmlns:xs="http://www.w3.org/2001/XMLSchema">
 
    <xs:element name="groupDto" type="groupDto"/>
 
    <xs:complexType name="groupDto">
        <xs:sequence>
            <xs:element name="id" type="xs:string" minOccurs="1"/>
            <xs:element name="name" type="xs:string" minOccurs="1"/>
            <xs:element name="departmentId" type="xs:string" minOccurs="0"/>
            <xs:element name="pointOfSaleDtoes" minOccurs="1">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="pointOfSaleDto" type="pointOfSaleDto" minOccurs="0"/>
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element name="restaurantSectionInfos" minOccurs="1">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="restaurantSectionInfo" type="idName" minOccurs="0"/>
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
        </xs:sequence>
    </xs:complexType>
 
    <xs:complexType name="pointOfSaleDto">
        <xs:sequence>
            <xs:element name="id" type="xs:string" minOccurs="1"/>
            <xs:element name="name" type="xs:string" minOccurs="1"/>
            <xs:element name="main" type="xs:boolean" minOccurs="1"/>
            <xs:element name="cashRegisterInfo" type="idName" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>
 
    <xs:complexType name="idName">
        <xs:sequence>
            <xs:element name="id" type="xs:string" minOccurs="1"/>
            <xs:element name="name" type="xs:string" minOccurs="1"/>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```
</details>
