
pipeline {

    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3.9'
        nodejs 'NodeJS22'
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds(abortPrevious: true)
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    environment {
        BACKEND_DIR = 'sms-track'
        FRONTEND_DIR = 'sms-track-ui'
    }

    stages {

        // ==========================================
        // 1. CHECKOUT SOURCE CODE
        // ==========================================

        stage('Checkout Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/akhileshkumar4953/sms-track.git'
            }
        }

        // ==========================================
        // 2. VERIFY PROJECT STRUCTURE
        // ==========================================

        stage('Verify Project Structure') {
            steps {
                bat '''
                    echo ========================================
                    echo CHECKING PROJECT STRUCTURE
                    echo ========================================

                    echo.
                    echo ===== ROOT DIRECTORY =====
                    dir

                    echo.
                    echo ===== BACKEND =====
                    dir sms-track

                    echo.
                    echo ===== FRONTEND =====
                    dir sms-track-ui

                    if not exist sms-track\\pom.xml (
                        echo ERROR: Backend pom.xml not found
                        exit /b 1
                    )

                    if not exist sms-track-ui\\package.json (
                        echo ERROR: Frontend package.json not found
                        exit /b 1
                    )

                    if not exist docker-compose.yml (
                        echo ERROR: docker-compose.yml not found
                        exit /b 1
                    )

                    echo.
                    echo PROJECT STRUCTURE VERIFIED
                '''
            }
        }

        // ==========================================
        // 3. BUILD SPRING BOOT BACKEND
        // ==========================================

        stage('Build Backend') {
            steps {
                dir('sms-track') {
                    bat '''
                        echo ========================================
                        echo BUILDING SPRING BOOT BACKEND
                        echo ========================================

                        java -version
                        mvn -version

                        mvn clean package -DskipTests

                        if errorlevel 1 (
                            echo BACKEND BUILD FAILED
                            exit /b 1
                        )

                        if not exist target\\learning-track-0.0.1-SNAPSHOT.jar (
                            echo ERROR: Executable JAR not found
                            exit /b 1
                        )

                        echo.
                        echo BACKEND BUILD SUCCESSFUL
                    '''
                }
            }
        }

        // ==========================================
        // 4. BUILD ANGULAR FRONTEND
        // ==========================================

        stage('Build Frontend') {
            steps {
                dir('sms-track-ui') {
                    bat '''
                        echo ========================================
                        echo BUILDING ANGULAR FRONTEND
                        echo ========================================

                        node --version
                        npm --version

                        if exist package-lock.json (
                            npm ci
                        ) else (
                            npm install
                        )

                        if errorlevel 1 (
                            echo NPM INSTALL FAILED
                            exit /b 1
                        )

                        npm run build

                        if errorlevel 1 (
                            echo FRONTEND BUILD FAILED
                            exit /b 1
                        )

                        echo.
                        echo FRONTEND BUILD SUCCESSFUL
                    '''
                }
            }
        }

        // ==========================================
        // 5. CHECK DOCKER
        // ==========================================

        stage('Check Docker') {
            steps {
                bat '''
                    echo ========================================
                    echo CHECKING DOCKER ENGINE
                    echo ========================================

                    docker version

                    if errorlevel 1 (
                        echo ERROR: DOCKER ENGINE NOT RUNNING
                        exit /b 1
                    )

                    docker compose version

                    if errorlevel 1 (
                        echo ERROR: DOCKER COMPOSE NOT AVAILABLE
                        exit /b 1
                    )

                    echo.
                    echo DOCKER CHECK SUCCESSFUL
                '''
            }
        }

        // ==========================================
        // 6. VALIDATE DOCKER COMPOSE
        // ==========================================

        stage('Validate Docker Compose') {
            steps {
                bat '''
                    echo ========================================
                    echo VALIDATING DOCKER COMPOSE
                    echo ========================================

                    docker compose config

                    if errorlevel 1 (
                        echo DOCKER COMPOSE CONFIGURATION FAILED
                        exit /b 1
                    )

                    echo.
                    echo DOCKER COMPOSE VALIDATION SUCCESSFUL
                '''
            }
        }

        // ==========================================
        // 7. BUILD DOCKER IMAGES
        // ==========================================

        stage('Docker Build') {
            steps {
                bat '''
                    echo ========================================
                    echo BUILDING DOCKER IMAGES
                    echo ========================================

                    docker compose build

                    if errorlevel 1 (
                        echo DOCKER BUILD FAILED
                        exit /b 1
                    )

                    echo.
                    echo DOCKER BUILD SUCCESSFUL
                '''
            }
        }

        // ==========================================
        // 8. DEPLOY APPLICATION
        // ==========================================

        stage('Deploy Application') {
            steps {
                bat '''
                    echo ========================================
                    echo DEPLOYING SMS TRACK APPLICATION
                    echo ========================================

                    docker compose up -d --remove-orphans

                    if errorlevel 1 (
                        echo APPLICATION DEPLOYMENT FAILED
                        exit /b 1
                    )

                    echo.
                    echo APPLICATION DEPLOYMENT SUCCESSFUL
                '''
            }
        }

        // ==========================================
        // 9. VERIFY DEPLOYMENT
        // ==========================================

        stage('Verify Deployment') {
            steps {
                bat '''
                    echo ========================================
                    echo VERIFYING APPLICATION CONTAINERS
                    echo ========================================

                    docker compose ps

                    echo.
                    echo ========================================
                    echo DOCKER CONTAINER STATUS
                    echo ========================================

                    docker ps

                    echo.
                    echo DEPLOYMENT VERIFICATION COMPLETED
                '''
            }
        }
    }

    // ==========================================
    // POST BUILD ACTIONS
    // ==========================================

    post {

        success {
            echo '''
            ========================================
            SMS TRACK PIPELINE SUCCESSFUL
            ========================================
            Backend Build       : SUCCESS
            Frontend Build      : SUCCESS
            Docker Build        : SUCCESS
            Application Deploy  : SUCCESS
            ========================================
            '''
        }

        failure {
            echo '''
            ========================================
            SMS TRACK PIPELINE FAILED
            ========================================
            Please check the failed Jenkins stage.
            ========================================
            '''
        }

        aborted {
            echo '''
            ========================================
            SMS TRACK PIPELINE ABORTED
            ========================================
            '''
        }

        always {
            echo 'SMS Track CI/CD Pipeline Execution Completed'
        }
    }
}
