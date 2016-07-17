```ruby
Feature: Claims Status functionality feature

	Background:
		Given User logged in as Claim Rep
		And Remove DB catche data
	
	@web
	Scenario: Claim status should be closed after full payment
		Given User is in ClaimCenter home page
		And Load Data from Database for excution
		When User Cretaes Claim
		And Cretae 1 Exposure
		And Make a Payment as full payment
		Then Check Claim Status for Closed
		And Check Claims Tasks "Claim Closed" in "Closed" Status


	Scenario Outline: Data Driven Test
		Given user navigates to SOFTWARETESTINGHELP.COM
		When user logs in using Username as <username> and Password <password>
		Then login should be successful
			
			Examples:
			|username	|password	|
			|Tom		|password1	|
			|Harry		|password2	|
			|Jerry		|password3	|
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
