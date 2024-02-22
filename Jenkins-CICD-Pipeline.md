### Download and Installation

Install jenkins from https://www.jenkins.io/download/  <br>
you need JAVA JDK 11 / 17 for installation


### Initial setup
- After successfully installing jenkins goto browser http://localhost:8080/   
- Unlock Jenkins using special key saved in local files
- Create User for Jenkins
- Goto Manage Jenkins > Plugins then install **Blue Ocean** and **nodejs** plugins  
- Goto Manage Jenkins > Tools and set up **NodeJS Installation**
- set name **nodejs** and install latest version of nodejs
![image](https://github.com/abdulmukit98/sqa/assets/56398175/38155437-1054-43fb-966c-e2642086bde6)


### Create Pipelines
- goto jenkins dashboard http://localhost:8080/
- Create new project 
- give project name, description and select **Pipeline** from category

### Configure Project
In project configure options
- Goto pipeline options
- save pipeline script

```
pipeline {
  agent any
  tools {nodejs "nodejs"}
  stages {
      
    stage('Build') {
      steps {
        git branch: 'main', url: 'https://github.com/abdulmukit98/sqa.git'
        bat '''cd backend
        npm install'''
      }
    }
    
    stage('Test') {
      steps {
        bat '''cd backend
        npm test'''
      }
    }
    
  }
}
```
<br><br>

- set **backend package.json** script following test criteria
```
"test": "npx jest --detectOpenHandles --forceExit"
```

- specify --forceExit otherwise test execution never stop
- we run two stages. One for build project, Other for testing it
- save it and click "Build Now"
- Open Blue Ocean and Inspect pipeline workflow
<br><br>

![image](https://github.com/abdulmukit98/sqa/assets/56398175/f4ac4bed-dab5-4f16-b3a2-f4b56e922133)

