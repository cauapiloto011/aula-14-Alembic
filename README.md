#configurar o alembic
#instalar a biblioteca
#pip install alembic
#pip install sqlalchemy

#no terminal inicie o alembic
#python -m alembic init alembic

#configurando a conexão com o db
# ----------------------------------------

#abra o arquivo alembic.init
#e procure a linha com essa informação:
# sqlalchemy.url = driver://user:pass@localhost/dbname
#altere para:
#sqlalchemy.url = sqlite:///escola.db


#conectando o alembic ao sqlalchemy
#-----------------------------------------

#abre o arquivo:
#alembic/env.py

#importe a Base no arquivo env.py
#from models import base
#encontre a linha com:
#target_metadata = None
#e altere para:
#target_metadata = Base.metadata

#criando as migrações - qualquer alteração no banco
#-----------------------------------

#no terminal rodar o comando:
#python -m alembic revision --autogenerate -m "criando as tabelas"

#para executar as alterações no banco rode o comando:
#python -m alembic upgrade head