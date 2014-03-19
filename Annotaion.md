# Spring 3 And Hibernate 4

### Hibernate 4

1. Entity class
   * @Entity - identify entity class
   * @Table(name = "USER") - map with table
   * @Id - this annotation use to define id field.
   * @Column(name = "ID", unique = true, nullable = false) - column tag use to define mapping table column.
          unique - this attribute define unique field. 
          nullable - this can be used to define nullabel or not 
          length  - this attribute use to define column length
   * @GeneratedValue(strategy = GenerationType.AUTO) - id field is unique and auto generated value.auto generated field define using this annotation. 