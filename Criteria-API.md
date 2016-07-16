# Predicates and Expressions

We would like create a new query using **and** and **or** expressions that is Expression on Criteria API. The result is a new Predicate, as you can see in the following code:

```java
public interface CriteriaBuilder {

	/**
	 * Create a disjunction of the given boolean expressions.
	 *
	 * @param x boolean expression
	 * @param y boolean expression
	 *
	 * @return or predicate
	 */
	Predicate or(Expression<Boolean> x, Expression<Boolean> y);

}
```

Notice that the **or** method will receive an Expression and will return a Predicate.

### Scenario 1 - Retrieving data with **and** and **or** expressions

We must create a search criteria with the following required steps:

- Must return just employees with 30 OR 28 yeas

- Must return the before query AND users working on third and second Department

An example about the query above can be:

```sql
select
	* 
from `employee` e
where
	(e.age = 30 or
	e.age = 28) and
	e.`department_id` = 37 or
	 e.`department_id` = 38;
```

Using Criteria API we can get the following code:

```java
	@Override
	public List<Employee> findUsingAgeAndDepartmentWithBoilerplateCriteriaApi(int firstAge, int secondAge, Department firstDepartment, Department secondDepartment) {
		CriteriaBuilder cb = manager.getCriteriaBuilder();
		CriteriaQuery<Employee> query = cb.createQuery(Employee.class);
		
		Root<Employee> root = query.from(Employee.class);
		
		Predicate predicateFirstAge = null;
		Predicate predicateSecondAge = null;
		if (firstAge > 0) {
			predicateFirstAge = cb.equal(root.get("age"), firstAge);
		}
		if (secondAge > 0) {
			predicateSecondAge = cb.equal(root.get("age"), secondAge);
		}
		Predicate orAge = cb.or(predicateFirstAge, predicateSecondAge);

		Predicate predicateFirstDepartment = null;
		Predicate predicateSecondDepartment = null;
		if (firstDepartment != null) {
			predicateFirstDepartment = cb.equal(root.get("department"), firstDepartment);
		}
		if (secondDepartment != null) {
			predicateSecondDepartment = cb.equal(root.get("department"), secondDepartment);
		}
		Predicate orDepartment = cb.or(predicateFirstDepartment, predicateSecondDepartment);
		
		Predicate finalPredicate = cb.and(orAge, orDepartment);
		
		CriteriaQuery<Employee> criteriaQuery = query.where(finalPredicate);
		
		TypedQuery<Employee> createQuery = manager.createQuery(criteriaQuery);
		
		return createQuery.getResultList();
	}
```

For less boilerplate code, we could remove a few Predicate variables, as you can see:

```java
	@Override
	public List<Employee> findUsingAgeAndDepartmentWithLessBoilerplateCriteriaApi(int firstAge, int secondAge, Department firstDepartment, Department secondDepartment) {
		CriteriaBuilder cb = manager.getCriteriaBuilder();
		CriteriaQuery<Employee> query = cb.createQuery(Employee.class);
		
		Root<Employee> root = query.from(Employee.class);
		
		Predicate predicateAge = null;
		if (firstAge > 0) {
			predicateAge = cb.equal(root.get("age"), firstAge);
		}
		if (secondAge > 0) {
			predicateAge = cb.or(predicateAge, cb.equal(root.get("age"), secondAge));
		}
		
		Predicate predicateDepartment = null;
		if (firstDepartment != null) {
			predicateDepartment = cb.equal(root.get("department"), firstDepartment);
		}
		if (secondDepartment != null) {
			predicateDepartment = cb.or(predicateDepartment, cb.equal(root.get("department"), secondDepartment));
		}
		CriteriaQuery<Employee> criteriaQuery = query.where(cb.and(predicateAge, predicateDepartment));
		
		TypedQuery<Employee> createQuery = manager.createQuery(criteriaQuery);
		
		return createQuery.getResultList();
	}
```

Notice that the two queries that you saw before will execute a query as follows:

```sql
	    select
	        employee0_.id as id1_1_,
	        employee0_.age as age2_1_,
	        employee0_.department_id as departme4_1_,
	        employee0_.name as name3_1_ 
	    from
	        employee employee0_ 
	    where
	        (
	            employee0_.age=28 
	            or employee0_.age=30
	        ) 
	        and (
	            employee0_.department_id=? 
	            or employee0_.department_id=?
	        )
```