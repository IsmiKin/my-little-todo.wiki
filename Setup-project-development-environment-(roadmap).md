Setup project development environment

1. [ ] Create Git repo
2. [ ] Compose .gitignore
3. [ ] Init projects
	* [ ] 3.1 **docker-compose** 
        * Backends services
        * Mongo
        * Mongo Admin UI
        * Migration (init data)	
 	* 3.2 **Backend** 
        * Basic express
        * Dependencies and scripts with yarn
        * Dockerfile
	* 3.3 **Frontend** 
        * Basic create-react boilerplate 
		- Dependencies and scripts with yarn
		- Linting
		- Dockerfile
		- Dev git hooks (ex: husky)

4. Makefile
 	* Linting
 	* Tests
 	* Local run
 	* Docker image builds
 	* docker-compose commands

5. Setup Dockerhub images repository
6. CI/CD
	* 6.1 CI CircleCI
		* Build Docker images
		* Run tests on docker image (orig. or test-one)
			* Unit tests
			* E2E tests (Nice to have - specially UI)
		* _(extra-bonus)_ Coverage reports * 
			*  _(extra-bonus)_ Or install plugin for Github repo (ex: Codeclimate, SonarCloud, codecov, coveralls..)
		* _(extra-bonus)_ Logging on 3-party (timber.io) + monitoring



:warning: **Not deployment planned yet** 