# Setup project development environment
***


1. [x] Create Git repo
2. [x] Compose .gitignore
3. [x] Init projects
	* [x] 3.1 **docker-compose** 
        * [x] Backends services
        * [x] Mongo
        * [x] Mongo Admin UI
        * [x]Migration (init data)	
 	* [x] 3.2 **Backend** 
        * [x] Basic express
        * [x] Dependencies and scripts with yarn
        * [x] Dockerfile
	* [x] 3.3 **Frontend** 
        * [x] Basic create-react boilerplate 
		- [x] Dependencies and scripts with yarn
		- [x] Linting
		- [x] Dockerfile
		- [x] Dev git hooks (ex: husky)

4. [x] Makefile
 	* [x] Linting
 	* [x] Tests
 	* [x] Local run
 	* [x] Docker image builds
 	* [x] docker-compose commands

5. [x] Setup Dockerhub images repository
6. [ ] CI/CD
	* [ ] 6.1 CircleCI
		* [x] Build Docker images
		* [x] Run tests on docker image (orig. or test-one)
			* [x] Unit tests
			* E2E tests (Nice to have - specially UI)
		* [ ] _(extra-bonus)_ Coverage reports * 
			* [ ] _(extra-bonus)_ Or install plugin for Github repo (ex: [Codeclimate](https://codeclimate.com), SonarCloud, codecov, coveralls..)
		* [ ] _(extra-bonus)_ Logging on 3-party ([Timber](http://timber.io)) + monitoring
                * [ ] CD with [Zeit](https://zeit.co/)