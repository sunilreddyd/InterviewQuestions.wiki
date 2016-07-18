```ruby
Feature: claimCenter claims status feature

	Background:
		Given user logged in as claimRep
		And remove db session data
	
	@web
	Scenario: claim status should be closed after full payment
		Given user is in claimCenter home page
		And load data from database for execution
		When create first notice of loss claim
		And create 1 exposure
		     |Field Name        |Field Value   |
		     |exposure name     |inland marine |
		     |property location |home address  |

		And make a payment as full payment
		Then check claim status for closed
		And check claims tasks "claim closed" in "closed" status


	Scenario Outline: Data Driven Test
		Given user navigates to SOFTWARETESTINGHELP.COM
		When user logs in using username as <username> and password <password>
		Then login should be successful
			
			Examples:
			|username	|password	|
			|tom		|password1	|
			|harry		|password2	|
			|jerry		|password3	|
```

```java
Hooks
	@Before
	public void beforeScenario() {}
	
	@After
	public void afterScenario() {}
	
	@Before("@web")
	public void beforeWebScenario() {}
	
	@After("@web")
	public void afterWebScenario() {}
