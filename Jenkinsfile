pipeline {
    agent any
    
    environment {
        // Définir ici les variables globales
        REPO_URL = 'https://github.com/elfaouzimarwane/ton-repo.git'  // ← Change ici
    }
    
    stages {
        stage('Info') {
            steps {
                echo "=========================================="
                echo "🚀 Démarrage du pipeline"
                echo "Branche en cours de build : ${env.BRANCH_NAME ?: 'N/A'}"
                echo "Numéro du build : ${env.BUILD_NUMBER}"
                echo "URL du repo : ${env.REPO_URL}"
                echo "=========================================="
            }
        }
        
        stage('Checkout') {
            steps {
                echo "📥 Récupération du code source..."
                
                // Méthode avec credentials (évite le rate limit)
                git branch: "${env.BRANCH_NAME ?: 'main'}",
                    url: "${env.REPO_URL}",
                    credentialsId: 'github-token'  // ← Ton credential ID
                
                echo "📂 Contenu du répertoire :"
                sh 'ls -la'
                echo "📜 Dernier commit :"
                sh 'git log -1 --oneline'
            }
        }
        
        stage('Build') {
            steps {
                echo "🔨 Étape de Build"
                
                script {
                    // Logique différente selon la branche
                    switch(env.BRANCH_NAME) {
                        case 'main':
                            echo "🏠 BUILD PRODUCTION (main)"
                            sh '''
                                echo "Build stable pour production..."
                                echo "Version: ${BUILD_NUMBER}"
                                # Ajoute ici tes vraies commandes de build
                                echo "Simulation build PROD ✅"
                            '''
                            break
                            
                        case ~/feature.*/:  // Regex: toute branche commençant par "feature"
                            echo "🧪 BUILD DEVELOPPEMENT (feature)"
                            sh '''
                                echo "Build de test pour nouvelle fonctionnalité..."
                                # Ajoute ici tes vraies commandes de build dev
                                echo "Simulation build DEV ✅"
                            '''
                            break
                            
                        default:
                            echo "❓ Branche : ${env.BRANCH_NAME}"
                            echo "Build standard..."
                    }
                }
            }
        }
        
        stage('Test') {
            steps {
                echo "🧪 Étape de Test"
                
                script {
                    if (env.BRANCH_NAME == 'main') {
                        echo "✅ Tests complets pour production"
                        sh '''
                            echo "Running full test suite..."
                            # Remplace par tes vrais tests
                            echo "Tests unitaires... ✅"
                            echo "Tests d'intégration... ✅"
                            echo "Tests de sécurité... ✅"
                        '''
                        
                    } else if (env.BRANCH_NAME?.startsWith('feature')) {
                        echo "⚡ Tests rapides pour feature"
                        sh '''
                            echo "Running quick tests..."
                            # Tests légers pour feature
                            echo "Tests unitaires... ✅"
                        '''
                        
                    } else {
                        echo "📝 Tests basiques"
                        sh 'echo "Tests minimaux..."'
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    branch 'feature*'
                }
            }
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        echo "🚀 DÉPLOIEMENT EN PRODUCTION"
                        sh '''
                            echo "Déploiement sur serveur de prod..."
                            # Ajoute ici tes commandes de déploiement prod
                            echo "Déploiement PROD simulé ✅"
                        '''
                        
                    } else if (env.BRANCH_NAME?.startsWith('feature')) {
                        echo "🔧 DÉPLOIEMENT EN STAGING (feature)"
                        sh '''
                            echo "Déploiement sur environnement de test..."
                            # Ajoute ici tes commandes de déploiement staging
                            echo "Déploiement STAGING simulé ✅"
                        '''
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo "📊 =========================================="
            echo "Pipeline terminé"
            echo "Branche : ${env.BRANCH_NAME ?: 'N/A'}"
            echo "Build #${env.BUILD_NUMBER}"
            echo "Durée : ${currentBuild.durationString}"
            echo "=========================================="
            
            // Nettoyage workspace (optionnel)
            cleanWs(cleanWhenNotBuilt: false, 
                    deleteDirs: true, 
                    disableDeferredWipeout: true)
        }
        
        success {
            echo "✅ SUCCÈS ! Build terminé sans erreur."
        }
        
        failure {
            echo "❌ ÉCHEC ! Voir les logs ci-dessus."
        }
        
        unstable {
            echo "⚠️ BUILD INSTABLE (tests échoués ?)"
        }
    }
}