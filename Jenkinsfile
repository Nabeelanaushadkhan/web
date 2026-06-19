pipeline
{
  agent any
   stages
   {
    stage('Checkout'){
    steps
    {
      git branch:'main',url:'https://github.com/Nabeelanaushadkhan/ww.git'
     }
     }
     stage('Build'){
     steps
     {
     sh 'mvn package'
     }
     }
     stage('Deploy'){
     steps
     {
       sh 'ansible-playbook -i Ansible/hosts.ini Ansible/playbook.yml -K'
     }
     }
     stage('Archive'){
     steps{
     archiveArtifacts artifacts:'target/*.war'
     }
     }
   }
}
     
      
