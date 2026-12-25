# Lab 13: Jenkins Pipeline as Code — Maven Builds, Parameters, and Groovy Scripts

**Execution environment:** Your assigned Ubuntu server  
**Submission repository:** `DevOps`  
**Submission directory:** `Labs/Lab13`  
**Screenshot directory:** `Labs/Lab13/screenshots`

Create a Jenkins Pipeline job and load the Hello World sample in the job editor. Then configure the same job to read a `Jenkinsfile` from GitHub. Observe the first build fail because the file is missing, commit the file, and run the pipeline again to verify the Build, Test, and Deploy stages. Then use a `post` block to see which actions run after a successful build and after a deliberate Test failure. Use Jenkins environment variables to control which stages run, then set a version and try two ways to bind a practice credential. Package the Java app with Maven and run the Pipeline with build parameters. Finally, load a separate Groovy script to run the stage functions.

```text
DevOps/
└── Labs/
    └── Lab13/
        ├── README.md
        ├── Lab13_Solution.pdf
        ├── assets/                  # Jenkins Pipeline examples
        └── screenshots/
            ├── task1_pipeline_script_sandbox.png
            ├── task1_pipeline_scm_config.png
            ├── task1_missing_jenkinsfile.png
            ├── task1_jenkinsfile_on_github.png
            ├── task1_pipeline_success.png
            ├── task2_post_success.png
            ├── task2_post_failure.png
            ├── task3_test_branch_condition.png
            ├── task3_build_even.png
            ├── task3_build_odd.png
            ├── task4_version_console.png
            ├── task4_environment_credentials_console.png
            ├── task4_with_credentials_console.png
            ├── task5_maven_tool_config.png
            ├── task5_maven_package_console.png
            ├── task6_build_parameters.png
            ├── task6_tests_enabled_console.png
            ├── task6_tests_skipped_console.png
            └── task7_groovy_pipeline_console.png
```

The images in `assets/` illustrate the steps. The labels and layout may vary by Jenkins version. Use your own Ubuntu server's IP address and capture your own work.

## Lab Objective

- Create a Jenkins Pipeline job and load the Hello World sample with the Groovy Sandbox enabled.
- Configure Jenkins to read a pipeline definition from a specific Git branch.
- Identify the error Jenkins reports when the configured `Jenkinsfile` is missing.
- Commit a Declarative `Jenkinsfile` to GitHub and verify that its three stages succeed.
- Compare the `post` actions that run after a successful build and after a failed build.
- Use Jenkins environment variables in a `when` expression to control whether a stage runs.
- Set a version in the Pipeline `environment` block and compare Pipeline-wide credentials with `withCredentials`.
- Select a Jenkins Maven installation and run `mvn package` in the **Build** stage.
- Use build parameters to control the **Test** stage and print the selected values in **Deploy**.
- Load a Groovy script from the workspace and call its functions from Pipeline stages.

## Prerequisites

- Your assigned Ubuntu server with Jenkins running from [Lab 12, Task 1](../Lab12/README.md#task-1-install-jenkins-and-complete-initial-setup). Open Jenkins at `http://YOUR_UBUNTU_IP:8000`.
- The Jenkins Pipeline, Git, and Credentials Binding plugins, and an account that can create jobs, add a practice credential, and configure tools.
- A GitHub account and access to the [Java Maven starter repository](https://github.com/WaqasSaleem47/java-maven-app/tree/jenkins-jobs).

## Task List

- [Task 1: Create a Jenkins Pipeline from Git](#task-1-create-a-jenkins-pipeline-from-git)
- [Task 2: Run Post Actions on Success and Failure](#task-2-run-post-actions-on-success-and-failure)
- [Task 3: Run Stages Conditionally](#task-3-run-stages-conditionally)
- [Task 4: Use Environment Variables and Credentials](#task-4-use-environment-variables-and-credentials)
- [Task 5: Package the Application with Maven](#task-5-package-the-application-with-maven)
- [Task 6: Run the Pipeline with Build Parameters](#task-6-run-the-pipeline-with-build-parameters)
- [Task 7: Load a Groovy Script from the Jenkinsfile](#task-7-load-a-groovy-script-from-the-jenkinsfile)
- [Final Submission Checklist](#final-submission-checklist)
- [Submission](#submission)

---

## Screenshot Rules

Read these rules before starting.

**Exam evaluation screenshots are not graded.** They are for practice only and do not count toward the lab marks.

1. Use an Ubuntu account whose terminal prompt shows your registered GitHub username before `@` and `ubuntu` as the hostname:

   ```text
   YourGitHubUsername@ubuntu:~$
   ```

   The spelling must match the `user_name` registered in the Student Marks Portal. The comparison is case-insensitive.

2. For terminal evidence, show your prompt, the requested commands, and the relevant output. For browser evidence, show the page and its address bar with your Ubuntu terminal visible beside it.
3. Follow the screenshot instruction directly below each step. Group only the commands requested for that screenshot.
4. Save readable, unedited PNGs inside `Labs/Lab13/screenshots/` with the exact filenames below.
5. Keep passwords and access tokens out of your screenshots and submission.
6. Capture your own work. The examples in `assets/` are for guidance.
7. Commit and push your completed `Labs/Lab13` directory to your `DevOps` repository before the deadline.

### Required Screenshot Filenames

Tasks 1 through 7 require these nineteen guided-task screenshots. Save them in `Labs/Lab13/screenshots/`:

```text
task1_pipeline_script_sandbox.png
task1_pipeline_scm_config.png
task1_missing_jenkinsfile.png
task1_jenkinsfile_on_github.png
task1_pipeline_success.png
task2_post_success.png
task2_post_failure.png
task3_test_branch_condition.png
task3_build_even.png
task3_build_odd.png
task4_version_console.png
task4_environment_credentials_console.png
task4_with_credentials_console.png
task5_maven_tool_config.png
task5_maven_package_console.png
task6_build_parameters.png
task6_tests_enabled_console.png
task6_tests_skipped_console.png
task7_groovy_pipeline_console.png
```

## Getting Started

Copy this lab's `README.md` and `assets/` into `Labs/Lab13/` in your existing `DevOps` repository. On your assigned Ubuntu server, create the directory for your evidence:

```bash
mkdir -p ~/DevOps/Labs/Lab13/screenshots
```

If your checkout is stored somewhere else, use its actual path.

---

## Task 1: Create a Jenkins Pipeline from Git

### Create the Pipeline Job and Load Hello World

1. Open the Jenkins dashboard and select **New Item**. Enter `my-pipeline`, select **Pipeline**, and click **OK**.

2. In **Pipeline**, set **Definition** to **Pipeline script**. Open **try sample Pipeline…** and select **Hello World**.

   ![Jenkins Pipeline script definition and the sample Pipeline menu](assets/01-pipeline-script-definition.webp)

3. Make sure **Use Groovy Sandbox** is checked.

   ![Jenkins Pipeline script editor with Use Groovy Sandbox checked](assets/02-hello-world-sandbox.webp)

   - Screenshot as `task1_pipeline_script_sandbox.png` — show the Hello World script and the checked **Use Groovy Sandbox** option.

   Select **Save**.

### Configure Git and Observe the First Build

4. On GitHub, fork the [starter repository](https://github.com/WaqasSaleem47/java-maven-app) to your own account. Clear **Copy the main branch only** when creating the fork so it includes `jenkins-jobs`. If you already have your own copy with that branch, use it. Open `jenkins-jobs` in your copy and check that there is no `Jenkinsfile` at the repository root before the first build.

5. Open **my-pipeline → Configure → Pipeline**. Use the settings below. The reference screenshot shows the instructor's URL, `https://github.com/WaqasSaleem47/java-maven-app.git`. Use your own copy's HTTPS URL so you can commit the `Jenkinsfile` to the same branch Jenkins builds.

   | Setting | Value |
   | --- | --- |
   | Definition | **Pipeline script from SCM** |
   | SCM | **Git** |
   | Repository URL | `https://github.com/YOUR_GITHUB_USERNAME/java-maven-app.git` |
   | Credentials | **- none -** for a public repository; select your saved GitHub credentials if your repository is private |
   | Branch Specifier | `*/jenkins-jobs` |
   | Script Path | `Jenkinsfile` |

   ![Git settings from the demo showing the starter repository and the jenkins-jobs branch](assets/03-scm-git-settings.webp)

   - Screenshot as `task1_pipeline_scm_config.png` — show the Git repository URL and branch specifier.

6. Select **Save → Build Now**. Open the build's **Console Output**. Jenkins expects a file named `Jenkinsfile` at the root of `jenkins-jobs`. Since the file is missing, look for `ERROR: Unable to find Jenkinsfile` and `Finished: FAILURE`.

   ![Jenkins console showing that the Jenkinsfile is missing and the build failed](assets/04-missing-jenkinsfile.webp)

   - Screenshot as `task1_missing_jenkinsfile.png` — show the missing-file error and the failed result.

### Add the Jenkinsfile and Run the Pipeline Again

7. On GitHub, open the `jenkins-jobs` branch of the repository you configured. From the repository root, select **Add file → Create new file** and name the file `Jenkinsfile` with no extension. Paste the following code:

   ```groovy
   pipeline {
     agent any
     stages {
       stage('Build') {
         steps { echo 'building the application...' }
       }
       stage('Test') {
         steps { echo 'testing the application...' }
       }
       stage('Deploy') {
         steps { echo 'deploying the application...' }
       }
     }
   }
   ```

   ![Example Jenkinsfile being created at the root of the jenkins-jobs branch on GitHub](assets/05-jenkinsfile-on-github.webp)

   Select **Commit changes** and commit directly to `jenkins-jobs`. Open the committed file on GitHub.

   - Screenshot as `task1_jenkinsfile_on_github.png` — show the committed `Jenkinsfile` on the `jenkins-jobs` branch with all three stages visible.

8. Return to **my-pipeline** and select **Build Now** again. Open the new build. In **Pipeline Overview**, check that **Checkout SCM**, **Build**, **Test**, and **Deploy** completed successfully. If that view is unavailable, open **Console Output** and look for all three stage messages and `Finished: SUCCESS`. The three stages print messages for this exercise.

   ![Successful Jenkins Pipeline Overview showing repository checkout and all three stages](assets/06-pipeline-success.webp)

   - Screenshot as `task1_pipeline_success.png` — show the successful checkout and stages in **Pipeline Overview** or the stage messages and successful result in **Console Output**.

**Screenshot Required:**

- `task1_pipeline_script_sandbox.png`
- `task1_pipeline_scm_config.png`
- `task1_missing_jenkinsfile.png`
- `task1_jenkinsfile_on_github.png`
- `task1_pipeline_success.png`

---

## Task 2: Run Post Actions on Success and Failure

Continue with the `my-pipeline` job and the `Jenkinsfile` on your `jenkins-jobs` branch from Task 1.

1. On GitHub, edit the `Jenkinsfile`. Add the `post` block **after** the closing brace of `stages` and **before** the final closing brace of `pipeline`:

   ```groovy
   post {
     always { echo 'Pipeline finished' }
     success { echo 'Pipeline succeeded' }
     failure { echo 'Pipeline failed' }
   }
   ```

   Select **Commit changes** and commit to `jenkins-jobs`.

2. In Jenkins, open **my-pipeline** and select **Build Now**. Open the new build and select **Post Actions** in **Pipeline Overview**. Verify that `always` and `success` ran. With the code above, they print `Pipeline finished` and `Pipeline succeeded`. If **Pipeline Overview** is unavailable, check **Console Output** for both messages and `Finished: SUCCESS`.

   ![Successful build showing the always and success conditions in Post Actions](assets/07-pipeline-post-success.webp)

   - Screenshot as `task2_post_success.png` — show the successful build and its two post actions or the corresponding console messages.

3. On GitHub, edit the `Jenkinsfile` again. Add the `error` line immediately after the `echo` in the **Test** stage. Keep the `post` block from step 1.

   ```groovy
   stage('Test') {
     steps {
       echo 'testing the application...'
       error("Forcing failure in test stage") // Triggers failure
     }
   }
   ```

   Select **Commit changes** and commit to `jenkins-jobs`.

4. Select **Build Now** again. In the new build, check that **Test** failed and **Deploy** was skipped. Under **Post Actions**, verify that `always` and `failure` ran. They print `Pipeline finished` and `Pipeline failed`. If **Pipeline Overview** is unavailable, check **Console Output** for `Forcing failure in test stage`, the skipped stage, both messages, and `Finished: FAILURE`.

   ![Failed Test stage, skipped Deploy stage, and the always and failure conditions in Post Actions](assets/08-pipeline-post-failure.webp)

   - Screenshot as `task2_post_failure.png` — show the failed build, skipped **Deploy** stage, and post actions in the graph or console.

**Screenshot Required:**

- `task2_post_success.png`
- `task2_post_failure.png`

---

## Task 3: Run Stages Conditionally

Use the same `my-pipeline` job and edit the `Jenkinsfile` on your `jenkins-jobs` branch. A `when` block goes inside a stage before `steps` and lets the stage run when its condition is true.

1. Open `http://YOUR_UBUNTU_IP:8000/env-vars.html`, using your Ubuntu server's IP address. Find `BUILD_NUMBER` in the list of Jenkins environment variables. It gives the current build's number.

2. In GitHub, update the **Test** stage as shown below. Remove the temporary `error(...)` line from Task 2 so **Test** can finish normally whenever it runs. Commit the change to `jenkins-jobs`.

   ```groovy
   stage('Test') {
     when {
       expression {
         env.BRANCH_NAME == 'dev'
       }
     }
     steps {
       echo 'testing the application...'
     }
   }
   ```

3. In Jenkins, open **my-pipeline** and select **Build Now**. Open **Pipeline Overview** or **Console Output** and check that **Test** was skipped while **Build** and **Deploy** ran. The condition runs **Test** only when `BRANCH_NAME` is `dev`. Jenkins provides `BRANCH_NAME` by default in [Multibranch Pipeline jobs](https://www.jenkins.io/doc/book/pipeline/multibranch/#additional-environment-variables); it is unset in this lab's regular Pipeline job.

   - Screenshot as `task3_test_branch_condition.png` — show that **Test** was skipped.

4. On GitHub, remove the entire `when` block from **Test**. Add the following condition to **Build**, leaving its `echo` under `steps`. Commit the change to `jenkins-jobs`.

   ```groovy
   stage('Build') {
     when {
       expression {
         env.BUILD_NUMBER.toInteger() % 2 == 0
       }
     }
     steps {
       echo 'building the application...'
     }
   }
   ```

5. Select **Build Now** and wait for the build to finish. Open its **Pipeline Overview** or **Console Output** and note the build number. Select **Build Now** again and check the next build's output. One build number will be even and the other odd.

   | Build number | Expected result |
   | --- | --- |
   | Even, for example `#6` | **Build** runs and prints `building the application...`. |
   | Odd, for example `#7` | **Build** is skipped. **Test** and **Deploy** still run. |

   - Screenshot as `task3_build_even.png` — show the even build number and that **Build** ran.
   - Screenshot as `task3_build_odd.png` — show the odd build number and that **Build** was skipped.

6. Remove the entire `when` block from **Build** and commit the change to `jenkins-jobs`. Leave the **Build**, **Test**, and **Deploy** stages and the `post` block in place.

**Screenshot Required:**

- `task3_test_branch_condition.png`
- `task3_build_even.png`
- `task3_build_odd.png`

---

## Task 4: Use Environment Variables and Credentials

Continue with `my-pipeline` and the `Jenkinsfile` on your `jenkins-jobs` branch. By now, the temporary `when` blocks from Task 3 should be gone.

### Set and Print the Version

1. Edit the `Jenkinsfile` on GitHub. Add this `environment` block inside `pipeline`, after `agent any` and before `stages`:

   ```groovy
   environment {
     NEW_VERSION = '1.3.0'
   }
   ```

2. In the **Build** stage, add the version line after the existing `echo`. The stage's `steps` should look like this:

   ```groovy
   steps {
     echo 'building the application...'
     echo "version: ${NEW_VERSION}"
   }
   ```

   Commit to `jenkins-jobs`, select **Build Now**, and open **Console Output**. Check that the build prints `version: 1.3.0` below the build message.

   - Screenshot as `task4_version_console.png` — show the build message and version.

### Bind a Practice Credential in the Environment Block

3. In Jenkins, open **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**. Use a dummy username and password for this masking demonstration.

   | Field | Value |
   | --- | --- |
   | Kind | **Username with password** |
   | Scope | **Global** |
   | Username | `lab-docker-user` |
   | Password | A made-up value that cannot sign in to Docker Hub |
   | ID | `Dockerhub-Credentials` |

   If that ID already belongs to your real Docker Hub credential from Lab 12, create the dummy credential as `Dockerhub-Credentials-Demo` and use that ID in both examples below.

4. In the same `environment` block, keep `NEW_VERSION` and add this line:

   ```groovy
   Dockerhub_Credentials = credentials('Dockerhub-Credentials')
   ```

   Jenkins creates `Dockerhub_Credentials_USR` and `Dockerhub_Credentials_PSW` for the username and password. Add these lines to **Build → steps** after the version line:

   ```groovy
   echo "Docker Hub credentials ${Dockerhub_Credentials_USR}"
   echo "Docker Hub credentials ${Dockerhub_Credentials_PSW}"
   ```

   Commit to `jenkins-jobs` and select **Build Now**. In **Console Output**, look for the two credential lines. Jenkins masks the password as `****`. The dummy username is also masked if the credential has **Treat username as secret** enabled.

   - Screenshot as `task4_environment_credentials_console.png` — show both credential lines with the password masked.

### Bind the Credential Only Within the Build Step

5. Edit the `Jenkinsfile` again. Remove the `Dockerhub_Credentials` assignment from `environment` and remove the two credential `echo` lines from **Build**. Keep `NEW_VERSION` and the version `echo`. After that `echo`, add this block inside **Build → steps**:

   ```groovy
   withCredentials([usernamePassword(credentialsId: 'Dockerhub-Credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
     echo "Docker Hub username: ${DOCKER_USER}"
     echo "Docker Hub password: ${DOCKER_PASS}"
   }
   ```

   The `DOCKER_USER` and `DOCKER_PASS` bindings are available only inside the `withCredentials` block.

6. Commit to `jenkins-jobs` and select **Build Now**. In **Console Output**, check for `version: 1.3.0`, the Docker Hub username line, and `Docker Hub password: ****`.

   - Screenshot as `task4_with_credentials_console.png` — show the username line and masked password from the scoped binding.

**Screenshot Required:**

- `task4_version_console.png`
- `task4_environment_credentials_console.png`
- `task4_with_credentials_console.png`

---

## Task 5: Package the Application with Maven

Jenkins can run the tools your project uses, such as npm, Gradle, or Maven. In this task, use Maven to package the Java application in `my-pipeline`.

### Remove the Task 4 Example Code

1. Open the `Jenkinsfile` on your `jenkins-jobs` branch.

   - In **Build**, remove the entire `withCredentials` block, including both credential `echo` lines. Remove any `_USR` or `_PSW` echo lines left from the first binding method.
   - Remove the Task 4 `environment` block containing `NEW_VERSION` and remove the version `echo` in **Build**.

### Configure Maven in Jenkins

2. Open **Manage Jenkins → Tools** (called **Global Tool Configuration** in the example). In the **Maven** section, reuse the installation named `Maven` if it is already configured. Otherwise, select **Add Maven**, set **Name** to `Maven`, enable **Install automatically**, and select the Maven version you used in [Lab 12, Task 2](../Lab12/README.md#task-2-configure-maven-and-nodejs-in-jenkins) under **Install from Apache**. Select **Save**. If you have a `maven-3` installation from Lab 12, keep it for those jobs.

   ![Jenkins Global Tool Configuration with a Maven installation named Maven](assets/09-maven-tool-configuration.webp)

   - Screenshot as `task5_maven_tool_config.png` — show the Maven installation named `Maven`.

### Use Maven in the Jenkinsfile

3. Inside `pipeline`, add this `tools` block immediately after `agent any`:

   ```groovy
   tools {
     maven 'Maven'
   }
   ```

   Jenkins makes the selected installation available on the agent's `PATH`. The name `Maven` must match the name in Jenkins **Tools**.

4. In **Build**, run `mvn package` right after the build message:

   ```groovy
   stage('Build') {
     steps {
       echo "Building the application..."
       sh 'mvn package'
     }
   }
   ```

5. Commit the changes to `jenkins-jobs`. In `my-pipeline`, select **Build Now** and open **Console Output**. Look for `mvn package`, the JAR Maven creates under `target/`, and `BUILD SUCCESS`.

   - Screenshot as `task5_maven_package_console.png` — show the successful Maven package result.

**Screenshot Required:**

- `task5_maven_tool_config.png`
- `task5_maven_package_console.png`

---

## Task 6: Run the Pipeline with Build Parameters

Continue with `my-pipeline` and the `Jenkinsfile` on your `jenkins-jobs` branch. Use build parameters to choose values when you run the job.

### Define and Read the Parameters

1. Inside `pipeline`, add the following `parameters` block immediately after `agent any` and before the `tools` block.

   ```groovy
   parameters {
     string(name: 'ENVIRONMENT', defaultValue: '1.1.0', description: 'Version to display on prod (e.g., 1.1.0, 1.2.0, 1.3.0)')
     choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Select the deployment Version')
     booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Do you want to run tests?')
   }
   ```

2. Replace the **Test** stage with the version below. The `when` condition reads `params.EXEC_TESTS`, using the same name as the checkbox.

   ```groovy
   stage('Test') {
     when {
       expression {
         params.EXEC_TESTS
       }
     }
     steps {
       echo 'testing the application...'
     }
   }
   ```

3. Replace the **Deploy** stage with the following code, then commit the changes to `jenkins-jobs`.

   ```groovy
   stage('Deploy') {
     steps {
       echo "Deploying version ${params.VERSION}"
       echo "Target: ${params.ENVIRONMENT}"
     }
   }
   ```

### Run the Build with Parameters

4. Return to `my-pipeline`. If the job still shows **Build Now**, run it once so Jenkins reads the new parameter definitions from Git. Once that build finishes, open **Build with Parameters**. The example shows the version dropdown and test checkbox; this lab's form uses `EXEC_TESTS` for the checkbox and also has an `ENVIRONMENT` text field.

   ![Jenkins Build with Parameters form showing the version dropdown and test checkbox](assets/10-build-with-parameters.webp)

   | Parameter | First run |
   | --- | --- |
   | **ENVIRONMENT** | Leave the default `1.1.0`. |
   | **VERSION** | Select `1.2.0`. |
   | **EXEC_TESTS** | Leave the checkbox checked. |

   - Screenshot as `task6_build_parameters.png` — show the three fields and their selected values before starting the build.

5. Select **Build**, then open **Console Output**. Look for `testing the application...`, `Deploying version 1.2.0`, and `Target: 1.1.0`.

   - Screenshot as `task6_tests_enabled_console.png` — show that **Test** ran and **Deploy** printed the selected values.

6. Open **Build with Parameters** again. Keep the same `ENVIRONMENT` and `VERSION`, clear **EXEC_TESTS**, and select **Build**. Verify that Jenkins skipped the **Test** stage and that **Deploy** still printed the selected values.

   The checkbox controls the **Test** stage. The `mvn package` command in **Build** still runs Maven's test phase.

   - Screenshot as `task6_tests_skipped_console.png` — show that **Test** was skipped and **Deploy** ran.

**Screenshot Required:**

- `task6_build_parameters.png`
- `task6_tests_enabled_console.png`
- `task6_tests_skipped_console.png`

---

## Task 7: Load a Groovy Script from the Jenkinsfile

Continue with `my-pipeline` and your `jenkins-jobs` branch. Put the stage functions in a separate Groovy file and call them from the Pipeline.

1. In your Java Maven app repository on GitHub, open `jenkins-jobs`. Create [`script.groovy`](assets/task7/script.groovy) at the repository root, next to the `Jenkinsfile`, and commit it to that branch:

   ```groovy
   def buildApp() {
       echo "App ${params.ENVIRONMENT}..."
       echo 'building the application...'
   }

   def testApp() {
       echo 'testing the application...'
   }

   def deployApp() {
       echo "deploying version ${params.VERSION}"
   }

   return this
   ```

   `return this` lets the Pipeline call the functions defined in the loaded script.

2. Replace your [`Jenkinsfile`](assets/task7/Jenkinsfile) with the complete code below and commit it to the same branch. The `init` stage loads `script.groovy` from the checked-out workspace into `gv`. The other stages call the functions on `gv`.

   ```groovy
   def gv

   pipeline {
       agent any

       parameters {
           string(name: 'ENVIRONMENT', defaultValue: '1.1.0', description: 'Version to display on prod (e.g., 1.1.0, 1.2.0, 1.3.0)')
           choice(name: 'VERSION', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Select the deployment Version')
           booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Do you want to run tests?')
       }

       stages {
           stage('init') {
               steps {
                   script {
                       gv = load "script.groovy"
                   }
               }
           }

           stage('build') {
               steps {
                   script {
                       gv.buildApp()
                   }
               }
           }

           stage('test') {
               when {
                   expression {
                       params.EXEC_TESTS
                   }
               }
               steps {
                   script {
                       gv.testApp()
                   }
               }
           }

           stage('deploy') {
               steps {
                   script {
                       gv.deployApp()
                   }
               }
           }
       }
   }
   ```

3. Once both files are on `jenkins-jobs`, open **my-pipeline → Build with Parameters**. Leave **ENVIRONMENT** at `1.1.0`, select **VERSION** `1.2.0`, and check **EXEC_TESTS**. Select **Build** and open **Console Output**. Look for these messages and `Finished: SUCCESS`:

   ```text
   App 1.1.0...
   building the application...
   testing the application...
   deploying version 1.2.0
   ```

   - Screenshot as `task7_groovy_pipeline_console.png` — show the messages printed by the Groovy functions and the successful result.

**Screenshot Required:**

- `task7_groovy_pipeline_console.png`

---

## Summary

You created `my-pipeline`, loaded the Hello World sample, and switched the job to Git. You used the build log to identify a missing `Jenkinsfile`, committed it to `jenkins-jobs`, and confirmed that Jenkins checked out the branch and ran each stage. Then you added a `post` block and verified that `always` ran after both builds, while Jenkins ran `success` or `failure` according to the result. You viewed the Jenkins environment variable list, checked when **Test** was skipped, and compared **Build** on consecutive even- and odd-numbered runs. You then set `NEW_VERSION` and compared the two credential bindings. After removing the demonstration code, you packaged the Java application with the Jenkins `Maven` tool. You ran the Pipeline with build parameters to control the **Test** stage and choose the values printed by **Deploy**. Finally, you loaded `script.groovy` in `init` and called its functions from `build`, `test`, and `deploy`.

## Final Submission Checklist

- [ ] I created `my-pipeline` as a Pipeline job and captured the Hello World sample with **Use Groovy Sandbox** checked.
- [ ] I configured **Pipeline script from SCM** with Git, `*/jenkins-jobs`, and the script path `Jenkinsfile`.
- [ ] I captured the first build's missing-file error and committed a root `Jenkinsfile` to `jenkins-jobs`.
- [ ] The next build completed the **Build**, **Test**, and **Deploy** stages successfully.
- [ ] I verified that `always` and `success` ran after a successful build.
- [ ] I forced the **Test** stage to fail, confirmed that **Deploy** was skipped, and verified that `always` and `failure` ran.
- [ ] I opened the Jenkins environment variable list and verified that **Test** was skipped with the branch condition.
- [ ] I verified that **Build** ran on the even build number and was skipped on the odd build number, then removed the condition.
- [ ] **Build** printed `version: 1.3.0`, and I captured the masked output from both credential methods.
- [ ] I removed the Task 4 example code, configured `Maven` in Jenkins, and verified that `mvn package` succeeded in **Build**.
- [ ] I ran builds with `EXEC_TESTS` checked and unchecked and verified the version and target messages in **Deploy**.
- [ ] My `Jenkinsfile` loaded `script.groovy`, and the console shows that the stage functions ran successfully.
- [ ] All nineteen required screenshots use the exact filenames in `Labs/Lab13/screenshots/` and show no secret values.
- [ ] `Lab13_Solution.pdf` contains my identity, captions, and the required evidence in step order.
- [ ] My `Labs/Lab13` directory is visible in my `DevOps` repository on GitHub.

## Submission

Save the PDF as `Labs/Lab13/Lab13_Solution.pdf`. Include your full name, registration number, and GitHub username. Add a short caption below each screenshot and keep the original screenshots in `Labs/Lab13/screenshots/`.

If your student repository ignores PDFs, stage the solution file with `git add -f Labs/Lab13/Lab13_Solution.pdf`.

Submit the URL of your own `DevOps/Labs/Lab13` directory.

## Official References

- [Jenkins: Getting started with Pipeline](https://www.jenkins.io/doc/book/pipeline/getting-started/)
- [Jenkins: Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)
- [Jenkins: Declarative Pipeline `post` conditions](https://www.jenkins.io/doc/book/pipeline/syntax/#post)
- [Jenkins: Pipeline `error` step](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/#error-error-signal)
- [Jenkins: Declarative Pipeline `when` directive](https://www.jenkins.io/doc/book/pipeline/syntax/#when)
- [Jenkins: Pipeline environment variables](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#using-environment-variables)
- [Jenkins: Add and use credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Jenkins: Declarative Pipeline `environment` directive](https://www.jenkins.io/doc/book/pipeline/syntax/#environment)
- [Jenkins: Credentials Binding and `withCredentials`](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/#withcredentials-bind-credentials-to-variables)
- [Jenkins: Manage tools](https://www.jenkins.io/doc/book/managing/tools/)
- [Jenkins: Declarative Pipeline `tools` directive](https://www.jenkins.io/doc/book/pipeline/syntax/#tools)
- [Jenkins: Declarative Pipeline `parameters` directive](https://www.jenkins.io/doc/book/pipeline/syntax/#parameters)
- [Jenkins: Handling Pipeline parameters](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#handling-parameters)
- [Jenkins: Load a Groovy script from the workspace](https://www.jenkins.io/doc/pipeline/steps/workflow-cps/#load-evaluate-a-groovy-source-file-into-the-pipeline-script)
- [Maven: Build lifecycle and the `package` phase](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Jenkins: Environment variable list page](https://javadoc.jenkins.io/hudson/model/EnvironmentContributor.EnvVarsHtml.html)
- [Jenkins: Groovy Sandbox and script approval](https://www.jenkins.io/doc/book/managing/script-approval/)
- [Jenkins: Pipeline Graph View](https://plugins.jenkins.io/pipeline-graph-view/)
- [GitHub: Fork a repository](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)
- [GitHub: Create a file in a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files)
