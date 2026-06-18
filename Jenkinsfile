pipeline
{
  agent any
   stages
   {
    stage('Checkout'){
    steps
    {
      git branch:'main',url:'https://github.com/Nabeelanaushadkhan/web.git'
     }
     }
     stage('Build'){
     steps
     {
     sh 'mvn compile'
     }
     }
     stage('Deploy'){
     steps
     {
     sh 'mvn package'
     }
     }
     stage('Archive'){
     steps{
     archiveArtifacts artifacts:'target/*war'
     }
     }
     stage('Output'){
       steps{
         sh ' ansible-playbook -i Ansible/hosts.ini Ansible/playbook.yml'
   }
 }
   }
}
     
      
