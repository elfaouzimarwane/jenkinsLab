pipeline {
    agent any
    
    stages {
        stage('Info') {
            steps {
                echo "=========================================="
                echo "🚀 Démarrage du pipeline"
                echo "Branche en cours de build : ${env.BRANCH_NAME}"
                echo "Numéro du build : ${env.BUILD_NUMBER}"
                echo "=========================================="
            }
        }
        
        stage('Checkout') {
            steps {
                echo "📥 Récupération du code source..."
                echo "Contenu du répertoire :"
                sh 'ls -la'
            }
        }
        
        stage('Build') {
            steps {
                echo "🔨 Étape de Build"
                
                script {
                    // Logique différente selon la branche
                    if (env.BRANCH_NAME == 'main') {
                        echo "🏠 BUILD PRODUCTION (main)"
                        echo "Commandes de build production ici..."
                        sh 'echo "Build stable pour production"'
                        
                    } else if (env.BRANCH_NAME == 'feature') {
                        echo "🧪 BUILD DEVELOPPEMENT (feature)"
                        echo "Commandes de build développement ici..."
                        sh 'echo "Build de test pour nouvelle fonctionnalité"'
                        
                    } else {
                        echo "❓ Branche inconnue : ${env.BRANCH_NAME}"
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
                        sh 'echo "Running full test suite..."'
                        
                    } else if (env.BRANCH_NAME == 'feature') {
                        echo "⚡ Tests rapides pour feature"
                        sh 'echo "Running quick tests..."'
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        echo "🚀 DÉPLOIEMENT EN PRODUCTION"
                        echo "Déploiement sur serveur de prod..."
                        
                    } else if (env.BRANCH_NAME == 'feature') {
                        echo "🔒 PAS DE DÉPLOIEMENT (feature)"
                        echo "C'est une branche de développement"
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo "📊 Pipeline terminé pour la branche ${env.BRANCH_NAME}"
        }
        success {
            echo "✅ SUCCÈS !"
        }
        failure {
            echo "❌ ÉCHEC !"
        }
    }
}
