# How to Identify and Resolve Hibernate N+1 SELECT's Problems
Hibernate n+1 problems only comes for one to many relationship.
Let say one example – Retailer with a one-to-many relationship with Product. One Retailer has many Products.
Select N + 1 is a data access anti-pattern where the database is accessed in a suboptimal way. Take a look at this code sample, then we'll discuss what is going on. Say you want to show the user all comments from all posts so that they can delete all of the nasty comments. 

Problem: Write a code to track the price of mobile phones. 
Analysis: MobileVendor has mutliple phoneModels and PhoneModel has price. To put it simple, there’s exists a one-to-many relationship between MobileVendor:PhoneModel.
class MobileVendor{
        long vendor_id;
        PhoneModel[] phoneModels;
        ...
 }
Okay, so you want to print out all the details of phone models. A naive O/R implementation would SELECT all mobile vendors and then do N additional SELECTs for getting the information of PhoneModel for each vendor.
-- Get all Mobile Vendors
 SELECT * FROM MobileVendor;
-- For each MobileVendor, get PhoneModel details
 SELECT * FROM PhoneModel WHERE MobileVendor.vendorId=?
As you see, the N+1 problem can happen if the first query populates the primary object and the second query populates all the child objects for each of the unique primary objects returned.

# Resolve N+1 SELECTs problem
## (i) HQL fetch join
"from MobileVendor mobileVendor **join fetch** mobileVendor.phoneModel PhoneModels"
Corresponding SQL would be (assuming tables as follows: t_mobile_vendor for MobileVendor and t_phone_model for PhoneModel)
SELECT * FROM t_mobile_vendor vendor **LEFT OUTER JOIN** t_phone_model model ON model.vendor_id=vendor.vendor_id
## (ii) Criteria query
Criteria criteria = session.createCriteria(MobileVendor.class);
criteria.setFetchMode("phoneModels", FetchMode.EAGER);

In both cases, our query returns a list of MobileVendor objects with the phoneModels initialized. Only one query needs to be run to return all the PhoneModel and MobileVendor information required.

***
# Hibernate @OneToMany Bidirectional Relationship
The term “bidirectional” literally means “functioning in two directions”, which is the concept that we will apply in our relationships between two Java objects. When we have a bidirectional relationship between objects, it means that we are able to access Object A from Object B, and Object B from Object A.

Bidirectional @OneToMany Relationship – Employer/Employee
When you traverse from the “Many” side to the “One” side, you only need to make reference to one object, which is why the Employee class holds a single reference to an Employer class via the private Employer employer instance variable.
However, when you traverse from the “One” to the “Many” side, you will need to hold a reference to MANY objects.

Does that make sense? Many-to-One equals one reference, One-to-Many equals many references.
So what will this look like? Well, it means that the Employer will need to hold many references to its Employees, and we accomplish this by storing them as a Collection.

In this example I will use a Set(avoid duplicates) of Employee objects in my Employer class file like so:
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class Employer
{
	private Long id;
	private String employerName;
	private Set<Employee> employees;
	
	@Id
	@GeneratedValue(strategy=GenerationType.AUTO)
	public Long getId()
	{
		return id;
	}
	public void setId(Long id)
	{
		this.id = id;
	}
	public String getEmployerName()
	{
		return employerName;
	}
	public void setEmployerName(String employerName)
	{
		this.employerName = employerName;
	}
	
	**@OneToMany(cascade=CascadeType.ALL, mappedBy="employer")**
	public Set<Employee> getEmployees()
	{
		return employees;
	}
	public void setEmployees(Set<Employee> employees)
	{
		this.employees = employees;
	}
}

Using the mappedBy Property on Bidirectional One-to-Many Relationship

The funny thing is that you don’t actually need to use the mappedBy property, but your database will be quite a mess if you don’t.

So I like to say that it’s mandatory to use the mappedBy property when creating a bidirectional relationship in Hibernate. And yes, I did mean to refer to ALL bidirectional relationships with that previous statement.

The mappedBy property is what we use to tell Hibernate which variable we are using to represent the parent class in our child class.

import javax.persistence.CascadeType;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.ManyToOne;

@Entity
public class Employee
{
	private Long id;
	private String employeeName;
	private Employer employer;
	
	@Id
	@GeneratedValue(strategy=GenerationType.AUTO)
	public Long getId()
	{
		return id;
	}
	public void setId(Long id)
	{
		this.id = id;
	}
	public String getEmployeeName()
	{
		return employeeName;
	}
	public void setEmployeeName(String employeeName)
	{
		this.employeeName = employeeName;
	}
	**@ManyToOne(cascade=CascadeType.ALL)**
	public Employer getEmployer()
	{
		return employer;
	}
	public void setEmployer(Employer employer)
	{
		this.employer = employer;
	}
}
--------------
DAO Layer
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

@Transactional
@Repository
public class EmployerDao
{
  @Autowired
  SessionFactory sessionFactory;
  
  public void save (Employer employer)
  {
  	Session session = sessionFactory.getCurrentSession();
  	
  	session.save(employer);
  }
	
}
-----
import java.util.HashSet;
import java.util.Set;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.ModelMap;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class HomeController
{
  @Autowired
  EmployerDao employerDao;
  
	@RequestMapping("test")
	public String test (ModelMap model)
	{
		Employer employer = new Employer();
		employer.setEmployerName("Employer 1");
		
		Set<employee> employees = new HashSet<employee>();
		
		Employee employee1 = new Employee();
		employee1.setEmployeeName("Trevor Page");
		employee1.setEmployer(employer);
		employees.add(employee1);
		
		Employee employee2 = new Employee();
		employee2.setEmployeeName("John Doe");
		employee2.setEmployer(employer);
		employees.add(employee2);
		
		employer.setEmployees(employees);
		
		employerDao.save(employer);

		return "testPage";
	}
}

### To persist all the objects correctly you’ll need to follow these generic steps:

    Instantiate/Load parent object
    Instantiate/Load child objects
    Set the parent object in the child objects
    Create a collection of child objects
    Set the collection of child objects on the parent
    Save the parent
