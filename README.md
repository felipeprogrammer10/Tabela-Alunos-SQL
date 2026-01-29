CREATE TABLE alunos (
    id SERIAL PRIMARY KEY,
	nome VARCHAR (100) NOT NULL,
	email VARCHAR (100) NOT NULL
UNIQUE,
    data_nascimento date
);

INSERT INTO alunos (nome,email,data_nascimento) VALUES
('1','Felipe','felipesamuel123@gmail.com','14/07/2006');
INSERT INTO alunos (nome,email,data_nascimento) VALUES
('2','Kamila','kamilarodrigues123@gmail.com','03/05/2004');
INSERT INTO alunos (nome,email,data_nascimento) VALUES
('3','João','joaopedro123@gmail.com','18/03/2005');
INSERT INTO alunos (nome,email,data_nascimento) VALUES
('4','Larissa','larissagomes123@gmail.com','01/10/2006');

CREATE TABLE cursos (
    id SERIAL PRIMARY KEY,
	titulo VARCHAR (100) NOT NULL,
	carga_horaria INTEGER NOT NULL,
	categoria TEXT
);

INSERT INTO cursos (titulo,carga_horaria,categoria) VALUES
('Banco de Dados','10','TI');
INSERT INTO cursos (titulo,carga_horaria,categoria) VALUES
('Paradigmas de Python','15','TI');
INSERT INTO cursos (titulo,carga_horaria,categoria) VALUES
('Linguagem C','14','TI');



CREATE TABLE matriculas (
    id SERIAL PRIMARY KEY,
	alunos_id INTEGER NOT NULL,
	cursos_id INTEGER NOT NULL,
	FOREIGN KEY (alunos_id) REFERENCES
alunos(id),
    FOREIGN KEY (cursos_id) REFERENCES
cursos(id),
	data_matricula DATE NOT NULL
);

INSERT INTO matriculas (id,alunos_id,cursos_id,data_matricula) VALUES
('1','1','2','29/01/2025');
INSERT INTO matriculas (id,alunos_id,cursos_id,data_matricula) VALUES
('2','1','1','17/12/2024');
INSERT INTO matriculas (id,alunos_id,cursos_id,data_matricula) VALUES
('3','2','3','20/04/2025');
INSERT INTO matriculas (id,alunos_id,cursos_id,data_matricula) VALUES
('4','3','1','26/03/2025');
INSERT INTO matriculas (id,alunos_id,cursos_id,data_matricula) VALUES
('5','4','2','19/11/2024');


SELECT*FROM alunos ORDER BY nome;nos-SQL
