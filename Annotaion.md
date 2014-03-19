# Spring 3 And Hibernate 4

### Hibernate 4

1. Entity class
   * @Entity - Specifies that the class is an entity. This annotation is applied to the entity class.
   * @Table(name = "USER") - Specifies entity class mapping table.
   * @Id - this annotation specifies id field.
   * @Column(name = "ID", unique = true, nullable = false) - column annotation specifies mapping column.
          unique - this attribute define unique field. 
          nullable - this can be used to define nullabel or not 
          length  - this attribute use to define column length
   * @GeneratedValue(strategy = GenerationType.AUTO) - id field is unique and auto generated value. auto generated field define using this annotation. 