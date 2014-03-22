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

ex - 

***

`   @Entity
   @Table(name = "SECTOR")
   public class Sector {
       private int id;
       private String code;
       private String name;

      @Id
	@Column(name = "ID", unique = true, nullable = false)
	@GeneratedValue(strategy = GenerationType.AUTO)
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	
	@Column(name = "CODE", nullable = false, length = 30)
	public String getCode() {
		return code;
	}
	public void setCode(String code) {
		this.code = code;
	}
	
	@Column(name = "NAME", nullable = false, length = 100)
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	} `
`   }`

2. One to Many relationship
   * One side mapping annotation 

   `@OneToMany(mappedBy = "company")`

   * Many side mapping annotation 

   `@ManyToOne
    @JoinColumn(name = "SECTOR_ID")`