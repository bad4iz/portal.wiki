`core/model/DbCoreNotOrm.php` главный класс бд
если надо наследуемся от него и задаем свою бд

либа http://www.notorm.com/

````
$coreDbModel = DbCoreNotOrm::getInstance();

//$coreDbModel->db->user()->insert(['name'=>'вася']);

foreach ($coreDbModel->db->application() as $application) {
  echo $application->author["name"] . ": $application[title]  <br>";
}

````