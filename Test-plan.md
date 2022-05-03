# 1 Introduction
## 1.1 Purpose and scope of document
Testing will be done to determine whether coded part of project works on its own and when deployed to the test environment.
The purpose of Test Documentation is to make clear what have been tested, when, and by who. Group itself also knows what and how to test.
## 1.2 Product and environment
* Product name: Relanima
* Built with: Unity
* Hardware: Large touch screen TV
* Gameplay overview: A 3D world where player takes care of animals in order to get pos- itive feedback form said animals.
## 1.3 Project constraints related to testing
The project will not have any end user testing. Comprehensive unit testing in game de- velopment is difficult due to most games having a global state. That means that in some cases it is not possible to isolate sensible parts of the game for unit tests.
## 1.4 Definitions, abbreviations and acronyms 
## 2 Quality Assurance Process
## 2.1 Manual Quality Assurance Process
The development team will write tests as they complete features for the project. GitHub’s version control is in use. Team uses pull requests.
The customer will be able to test features when they are ready for testing. First stand alone versions of said features are sent to the customer. When the features have been integrated into the main version the customer will gain access to said version.
## 2.2 Automated Quality Assurance Process
As of yet no automatic tests exist.
# 3 Testing process
The development team has decided that every member will write tests to their own code whenever appropriate. When the developer has committed their code the rest of the team will check the feature and give feedback for it.
## 3.1 General approach
The development team has decided that every member tests their own code in what- ever way they see fit. When the developer has committed their code the rest of the team will also check the feature and give feedback.
## 3.2 Definition of done and goals
1. Did you write the feature? Did you compare the functionality to the use case/user story? Does it do what the use case/user story needs it to do?
2. Did you add your functionality to the technical documentation? Can your team access the code and documentation? Have your written down any necessary instructions to the customer?
3. Did you test it? Did it work as a separate entity? Did it work with the rest of the program? Did anything break?
4. Has a code review been done by your team?
5. Have you sent the current version to the customer?
Goals for testing is find any initial bugs and issues with the code, either relating to the specific feature, or when integrating the feature to the main branch.
## 3.3 Testing roles
Developer: The developer does the initial testing to check for any bugs or other issues. The team: when the developer has committed their change the development team tests the feature and gives feedback.
The customer: when the team has accepted the feature it is sent to the customer for testing and feedback.
## 3.4 Test schedule
Last possible date for testing is QA-week. All other testing is done during development.
## 3.5 Test documentation
Test cases can be found in section 4 of this document. In addition, the project manager will write a test report.
# 4 Test cases 
## 4.1 Unit testing
The developer who is developing said feature does initial testing on said feature. After this the feature is shared to the development team and additional testing and feedback is given on said feature.
Since the developed product is a game unit testing as such is not possible (as men- tioned in section 1.3).
## 4.2 Integration testing
When a stand alone feature is tested and accepted by the development team and cus- tomer, it will be integrated to the main branch. After this the entity will be tested and checked for bugs.
## 4.3 System testing
As this project doesn’t have access to actual end users the development team tests the program alongside the customer. The development team also has access to surrogate end-users, who might be used for testing at a later stage.
## 4.4 Special testing
If the team decides to use surrogate end users we will need to schedule and plan tests and tasks for these testers.
## 4.5 Acceptancetesting
The customer will perform the last tests and accept or reject them.
## 5 Adopted Tools
## 5.1 Unity test environment
The initial environment used for testing is Unity’s own testing environment.
## 5.2 Physical testing environment
The customer has promised to provide a touch screen TV for testing purposes, which can be accessed at the Tampere University.

# Documents

## Test plan
Below you'll find the documentation for our test plan in PDF format.

Final version
[G02_Test_report_final.pdf](https://github.com/dmitrymarokhonov/GroupX-Activation-game/files/8608412/G02_Test_report_final.pdf)


V1
[Relanima_Test_Plan_v1.pdf](https://github.com/dmitrymarokhonov/GroupX-Activation-game/files/8314246/Relanima_Test_Plan_v1.pdf)

## Usability tests
[UsabilityTestPlan.pdf](https://github.com/dmitrymarokhonov/GroupX-Activation-game/files/8530490/UsabilityTestPlan.pdf)
[Usability_test_form.pdf](https://github.com/dmitrymarokhonov/GroupX-Activation-game/files/8530501/Usability_test_form.pdf)


## Functional tests
[Functional_tests.pdf](https://github.com/dmitrymarokhonov/GroupX-Activation-game/files/8530494/Functional_tests.pdf)


