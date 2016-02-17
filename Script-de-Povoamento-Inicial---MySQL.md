**Script de Povoamento Inicial - MySQL**

INSERT INTO perguntas VALUES(1 , 'Onde você deseja fazer as unhas ?');
INSERT INTO pergunta_respostas VALUES(1 , 'em casa');
INSERT INTO pergunta_respostas VALUES(1 , 'Perto Do Trabalho');
INSERT INTO pergunta_respostas VALUES(1 , 'adoro ir ao salão !');

INSERT INTO perguntas VALUES(2 , 'Como você está hoje ?');
INSERT INTO pergunta_respostas VALUES(2 , 'Sofisticada');
INSERT INTO pergunta_respostas VALUES(2 , 'Criativa');
INSERT INTO pergunta_respostas VALUES(2 , 'Divertida');
INSERT INTO pergunta_respostas VALUES(2 , 'Baladeira');
INSERT INTO pergunta_respostas VALUES(2 , 'Romântica');
INSERT INTO pergunta_respostas VALUES(2 , 'Clássica');
INSERT INTO pergunta_respostas VALUES(2 , 'Aceito Sugestões');

INSERT INTO perguntas VALUES(3 , 'Você precisa fazer :');
INSERT INTO pergunta_respostas VALUES(3 , 'pé');
INSERT INTO pergunta_respostas VALUES(3 , 'mão');
INSERT INTO pergunta_respostas VALUES(3 , 'pé e mão');

INSERT INTO perguntas VALUES(4 , 'Você prefere... ');
INSERT INTO pergunta_respostas VALUES(4 , 'mesma profissional');
INSERT INTO pergunta_respostas VALUES(4 , 'profisionais diferentes');
/***********************************************************************************************************************************/
INSERT INTO servicos (`DURACAO_MEDIA_EM_MINUTOS`,`NOME`) VALUES (15,'MANICURE');
INSERT INTO servicos (`DURACAO_MEDIA_EM_MINUTOS`,`NOME`) VALUES (20,'PEDICURE');

INSERT INTO USUARIOS(END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,
	END_NOME_RUA,END_NUM_RUA,NOME,URL_FOTO,EMAIL,DATA_NASCIMENTO,SEXO,FACEBOOK_ID) 
	VALUES("05346-000","JAGUARE","SAO PAULO","","SP","RUA","BOLONHA","34","BENTINHO1983","","ajjdce@ig.com.br","20/11/1982",'M',"");

INSERT INTO USUARIOS(END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,
	END_NOME_RUA,END_NUM_RUA,NOME,URL_FOTO,EMAIL,DATA_NASCIMENTO,SEXO,FACEBOOK_ID)  
	VALUES("22376-000","JD. ZACARIAS","SAO PAULO","AP 133 BLOCO 2","SP","PCA","DIDI","233",
		"DR_APOCALIPSE666","","kalapanga@uol.com.br","11/05/1970",'M',"");
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME) 
values
(2.5,"SEG-SAB: 18-23","01221-000","PQ DAS PEDRAS","SAO PAULO","","SP","RUA","ONORIO SOARES","171","FIQUE LINDA");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2', '12345678901', 'Bozo da Silva');
INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('1.5', '29878876510', 'Boiolino de Jesus');

INSERT INTO profissionais_estabelecimentos VALUES(1,1);
INSERT INTO profissionais_estabelecimentos VALUES(1,2);

INSERT INTO profissionais_servicos VALUES(1,1,25.15);
INSERT INTO profissionais_servicos VALUES(1,2,23.20);
INSERT INTO profissionais_servicos VALUES(2,1,32.55);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(3.5,"SEG-SAB: 18-24","03421-000","PQ CURUMIM","SAO PAULO","","SP","RUA","CARLINHOS AGUIAR","171","SALAO P TUDO TEM JEITO");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('5', '12777665289', 'Tesourinha Duarte');

INSERT INTO profissionais_estabelecimentos VALUES(2,3);

INSERT INTO profissionais_servicos VALUES(3,1,25.15);
INSERT INTO profissionais_servicos VALUES(3,2,23.20);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(3,"SEG-SAB: 18-24","05621-000","VILA IEIE","SAO PAULO","AP 3 BLOCO 1","SP","RUA","JESUINO PERI-PERI","171","BELEZA POE MESA");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('3', '66552444190', 'Claudenice Pereira');

INSERT INTO profissionais_estabelecimentos VALUES(3,4);

INSERT INTO profissionais_servicos VALUES(4,1,22);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(1,"SEG-SAB: 18-24","09101-000","JD ADALBERTO","SAO PAULO","AP 22 BLOCO 2","SP","AV","RUI BARBOSA","171","BELEZA E CIA");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('5', '99817266556', 'Ideusina Martins');

INSERT INTO profissionais_estabelecimentos VALUES(4,5);

INSERT INTO profissionais_servicos VALUES(5,1,21.32);
INSERT INTO profissionais_servicos VALUES(5,2,19.90);
/***********************************************************************************************************************************/

INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(2,"SEG-SAB: 18-24","07821-000","JD CIPRIANO","SAO PAULO","","SP","PCA","OSWALDO CAFFE","171","VEM Q TEM BELEZA");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('1.5', '17776525664', 'Aricléuson Camargo');

INSERT INTO profissionais_estabelecimentos VALUES(5,6);

INSERT INTO profissionais_servicos VALUES(6,2,25.33);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(1,"SEG-SAB: 18-24","03411-056","PQ CASIMIRO","SAO PAULO","CASA 2","SP","RUA","ASTROGILDA","171","QUEM AMA O FEIO BONITO LHE PARECE");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('5', '99817266556', 'Ideusina Martins');

INSERT INTO profissionais_estabelecimentos VALUES(6,7);

INSERT INTO profissionais_servicos VALUES(7,1,24.10);
INSERT INTO profissionais_servicos VALUES(7,2,26.40);
/***********************************************************************************************************************************/

INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(5,"SEG-SAB: 18-24","03477-000","JD QUERO-QUERO","SAO PAULO","","SP","AV","WILSINHO","171","BABA BABY SALAO");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('3', '99871665545', 'Claudete Menezes');

INSERT INTO profissionais_estabelecimentos VALUES(7,8);

INSERT INTO profissionais_servicos VALUES(8,1,27.43);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(4,"SEG-SAB: 18-24","05564-000","JD GAGA","SAO PAULO","CASA 5","SP","RUA","CASSIANO GABUS MENDES","171","SALAO BEIJINHO NO OMBRO");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('3', '99878997615', 'Ezequiel Antunes');
INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2.5', '00176555489', 'Etevaldo Aguiar');
INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2', '99008997651', 'Cateuzina Virgilio Carmim');

INSERT INTO profissionais_estabelecimentos VALUES(8,9);
INSERT INTO profissionais_estabelecimentos VALUES(8,10);
INSERT INTO profissionais_estabelecimentos VALUES(8,11);

INSERT INTO profissionais_servicos VALUES(9,1,23.20);
INSERT INTO profissionais_servicos VALUES(9,2,23.20);
INSERT INTO profissionais_servicos VALUES(10,1,25.33);
INSERT INTO profissionais_servicos VALUES(10,2,25.33);
INSERT INTO profissionais_servicos VALUES(11,1,27.50);
INSERT INTO profissionais_servicos VALUES(11,2,27.50);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(4,"SEG-SAB: 18-24","04578-001","PQ JAJA","SAO PAULO","","SP","RUA","IMENSO PESAR","171","SALAO DETONANDO AS INIMIGA");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2.5', '00176555489', 'Etevaldo Aguiar');
INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2', '99008997651', 'Cateuzina Virgilio Carmim');

INSERT INTO profissionais_estabelecimentos VALUES(9,12);
INSERT INTO profissionais_estabelecimentos VALUES(9,13);

INSERT INTO profissionais_servicos VALUES(12,2,37.10);
INSERT INTO profissionais_servicos VALUES(13,2,28);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(1.5,"SEG-SAB: 18-24","01019-300","JD AZILO","SAO PAULO","","SP","AV","TOMA TOMA","171","SALAO MEU DENGUINHO");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('2', '77956478910', 'Crisiuna de Souza');

INSERT INTO profissionais_estabelecimentos VALUES(10,14);

INSERT INTO profissionais_servicos VALUES(14,1,26.50);
INSERT INTO profissionais_servicos VALUES(14,2,25);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(3,"SEG-SAB: 18-24","15353-500","JD TRAS DOS MONTES","SAO PAULO","","SP","TRAVESSA","LOGO ALI","171","SALAO QUERO-QUERO");

INSERT INTO profissionais (`AVALIACAO`, `CPF`, `NOME`) VALUES ('4.5', '99078667851', 'Carminha Pereira');

INSERT INTO profissionais_estabelecimentos VALUES(11,15);

INSERT INTO profissionais_servicos VALUES(15,1,29.50);
INSERT INTO profissionais_servicos VALUES(15,2,29.50);
/***********************************************************************************************************************************/
INSERT INTO 
estabelecimentos(AVALIACAO,DIA_HORA_FUNCIONAMENTO,
END_CEP,END_BAIRRO,END_CIDADE,END_COMPLEMENTO,END_ESTADO,END_LOGRADOURO,END_NOME_RUA,END_NUM_RUA,NOME)
values
(3,"SEG-SAB: 18-24","06675-600","PQ AGUA VERDE","SAO PAULO","AP 14 BLOCO 24","SP","AV","STA AJUDA","171","SALAO HOJE TEM");
/***********************************************************************************************************************************/
INSERT INTO `babette`.`comentarios` (`AUTOR`, `MENSAGEM`) VALUES ('joaninha', 'uma droga esse salao');
INSERT INTO `babette`.`comentarios` (`AUTOR`, `MENSAGEM`) VALUES ('catalao', 'excelentes profissionais');


