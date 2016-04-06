<div class="col-sm-9 col-xs-12">
        <div ng-show="!textoCandidatura" class="ng-hide">
            <a class="pull-right" href="#!/candidatura">Editar candidatura anterior</a></div>
            <div class="secao" id="candidatura" ng-show="textoCandidatura">
                <a class="pull-right" href="#!/candidatura"><div class="editar"></div></a>
                <h2 class="ng-binding"><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-candidatura.png">Candidato a deputado federal em 2014, número 1120, PP - RJ</h2>
                <div class="row ng-hide" ng-show="!!politico.vice">
                    <div class="col-sm-3 topico">
                        <p>Vice</p>
                    </div>
                    <div class="col-sm-9">
                        <p><a href="" class="ng-binding"><img ng-src="" class="foto-politico-sm"> </a></p>
                    </div>
                </div>
                <div class="row ng-hide" ng-show="!!politico.suplente1">
                    <div class="col-sm-3 topico">
                        <p>Primeiro Suplente</p>
                    </div>
                    <div class="col-sm-9">
                        <p><a href="" class="ng-binding">
                            <img ng-src="" class="foto-politico-sm"> 
                        </a></p>
                    </div>
                </div>
                <div class="row ng-hide" ng-show="!!politico.suplente2">
                    <div class="col-sm-3 topico">
                        <p>Segundo Suplente</p>
                    </div>
                    <div class="col-sm-9">
                        <p><a href="" class="ng-binding">
                            <img ng-src="" class="foto-politico-sm"> 
                        </a></p>
                    </div>
                </div>
                <div class="row ng-hide" ng-show="!!politico.titular">
                    <div class="col-sm-3 topico">
                        <p class="ng-binding"></p>
                    </div>
                    <div class="col-sm-9">
                        <p><a href="" class="ng-binding">
                            <img ng-src="" class="foto-politico-sm">
                            
                        </a></p>
                    </div>
                </div>
                <div class="row">
                    <div class="col-sm-3 topico">
                        <p>Coligação</p>
                    </div>
                    <div class="col-sm-9">
                        <p ng-show="politico.coligacao" class="ng-binding">PMDB / PP / PSC / PSD / PTB</p>
                        <p ng-show="!politico.coligacao" class="ng-hide">Sem coligação</p>
                    </div>
                </div>
                <!-- ngRepeat: v in politico.ultvotos --><div class="row ng-scope" ng-repeat="v in politico.ultvotos">
                    <div class="col-sm-3 topico">
                        <p ng-show="$first" class="">Votos</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">464.572 (6.10 %)  - eleito</p>
                    </div>
                </div><!-- end ngRepeat: v in politico.ultvotos -->
            </div>
            <div class="secao pergunta ng-hide" ng-show="showPergunta">
                <h2 class="ng-binding">Faça uma pergunta a Jair Bolsonaro</h2>
                <p class="ng-binding">Jair Bolsonaro respondeu <span class="ng-binding"> de </span> perguntas. Pergunte você também.</p>
                <button class="btn btn-lg btn-primary pull-left bt-secao" onclick="location='#!/pergunta'">Enviar pergunta</button>
                <span class="obs-pergunta">Você vai receber a resposta do político por email</span>
                <div class="clearfix"></div>
            </div>
            <div class="secao pergunta" ng-show="showNaoCadastrado || false">
                <h2 class="ng-binding">Jair Bolsonaro é você?</h2>
                <p>Cadastre-se para responder perguntas dos eleitores e completar seu perfil.</p>
                <button class="btn btn-lg btn-primary pull-left bt-secao" ng-click="cadastroPolitico()">Fazer cadastro</button><span class="obs-pergunta">É grátis!</span>
                <div class="clearfix"></div>
            </div>
            <div class="secao ng-hide" id="perguntas" ng-show="showPerguntas">
            	<h2><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-perguntas.png">Perguntas e respostas</h2>
                <ul class="perguntas">
                	<!-- ngRepeat: resposta in respostas -->
                </ul>                
            </div>
            <div class="secao" id="ideologia">
                <a class="pull-right" href="#!/ideologia"><div class="editar"></div></a>
                <h2><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-ideologia.png">Ideologia</h2>
                <div class="row vazio ng-hide" ng-show="showEditarIdeologia">
                    <div class="col-xs-12">
                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/vazio/ideologia.png">
                        <p>
                            Direita ou esquerda?<br>
                            Liberal ou conservador?
                        </p>
                        <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/ideologia'">Editar ideologia</button>
                    </div>
                </div>
                <div class="row" ng-show="economia">
                    <div class="col-sm-3 topico">
                        <p><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/ideologia-economia.png">Economia</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding"><span class="ng-binding">Direita.</span> Acredita que a eficiência e a riqueza geradas pela livre competição e os impostos baixos impulsionam a economia e fazem a sociedade como um todo ficar melhor.</p>
                    </div>
                </div>
                <div class="row" ng-show="sociedade">
                    <div class="col-sm-3 topico">
                        <p><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/ideologia-sociedade.png">Sociedade</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding"><span class="ng-binding">Conservador.</span> Acredita que certos hábitos vão contra a família, a moral e os bons costumes, e cabe ao Estado protegê-los.</p>
                    </div>
                </div>
                <div class="row" ng-show="radicalismo">
                    <div class="col-sm-3 topico">
                        <p><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/ideologia-radicalismo.png">Radicalismo</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding"><span class="ng-binding">Radical.</span> Defende seus ideais a todo custo.</p>
                    </div>
                </div>
                <!-- ngRepeat: prioridade in prioridades --><div class="row ng-scope" ng-repeat="prioridade in prioridades">
                    <div class="col-sm-3 topico">
                        <p class="ng-binding"><img ng-src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/ideologia-prioridade1.png" src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/ideologia-prioridade1.png">Prioridade 1</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding"><span class="ng-binding">Segurança.</span> Combate ao crime, Ordem pública.</p>
                    </div>
                </div><!-- end ngRepeat: prioridade in prioridades -->
            </div>
            <div class="secao" id="historico">
                <a class="pull-right" href="#!/historico"><div class="editar"></div></a>
                <h2><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-historico.png">Histórico</h2>
                <div class="row vazio ng-hide" ng-show="!politico.partidos &amp;&amp; !politico.biografia">
                    <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/vazio/historico.png">
                    <p>
                        Biografia ilibada ou manchada?<br>
                        Fiel ao partido ou caixeiro-viajante?
                    </p>
                    <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/historico'">Completar histórico</button>
                </div>
                <div class="row" ng-show="politico.partidos">
                    <div class="col-xs-12">
                        <h4>Trocas de partido</h4>
                    </div>
                </div>
                <div class="row ng-hide" ng-show="!politico.partidos &amp;&amp; politico.biografia">
                    <div class="col-xs-12">
                        <a href="#!/historico">Editar partidos</a>
                    </div>
                </div>
                <!-- ngRepeat: partido in politico.partidos --><div class="row ng-scope" ng-repeat="partido in politico.partidos">
                    <div class="col-xs-3">
                        <p class="partido ng-binding">PPB</p>
                    </div>
                    <div class="col-xs-9">
                        <p class="ng-binding">1995 - 2003</p>
                    </div>
                </div><!-- end ngRepeat: partido in politico.partidos --><div class="row ng-scope" ng-repeat="partido in politico.partidos">
                    <div class="col-xs-3">
                        <p class="partido ng-binding">PTB</p>
                    </div>
                    <div class="col-xs-9">
                        <p class="ng-binding">2003 - 2005</p>
                    </div>
                </div><!-- end ngRepeat: partido in politico.partidos --><div class="row ng-scope" ng-repeat="partido in politico.partidos">
                    <div class="col-xs-3">
                        <p class="partido ng-binding">PP</p>
                    </div>
                    <div class="col-xs-9">
                        <p class="ng-binding">2005 - hoje</p>
                    </div>
                </div><!-- end ngRepeat: partido in politico.partidos -->
                <div class="row" ng-show="politico.biografia || (!politico.biografia &amp;&amp; politico.partidos)">
                    <div class="col-xs-12">
                    <h4>Biografia</h4>
                    <p ng-show="politico.biografia" ng-bind-html="htmlBiografia" class="ng-binding ng-hide"></p>
                    <p ng-show="!politico.biografia" class=""><a href="#!/historico">Editar biografia</a></p>
                    </div>
                </div>
            </div>
            <div class="secao" id="opinioes">
                <h2><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-opiniao.png">Opiniões</h2>
                <div class="row vazio ng-hide" ng-show="!politico.questoes">
                    <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/vazio/opinioes.png">
                    <p>
                        Aborto? Maioridade penal?<br>
                        Bolsa-família?
                    </p>
                    <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/opinioesgerais'">Editar opiniões</button>
                </div>
                <ul class="subsecao">
                	<!-- ngRepeat: (grupo, qGrupo) in questoes --><li ng-repeat="(grupo, qGrupo) in questoes" class="ng-scope">
                        <a class="pull-right" href="#!/opinioesgerais"><div class="editar"></div></a>
                        <h3 ng-show="grupo==&quot;0&quot;" class="">Temas Gerais</h3>
                        <h3 ng-show="grupo==&quot;1&quot;" class="ng-hide">Temas Federais</h3>
                        <h3 ng-show="grupo==&quot;2&quot;" class="ng-hide">Temas Estaduais</h3>
                        <h3 ng-show="grupo==&quot;3&quot;" class="ng-hide">Temas Municipais</h3>

                        <a ng-show="qGrupo.length == 0" href="#!/opinioesgerais" class="ng-hide">Editar opiniões</a>

                        <!-- ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Redução da idade mínima a partir da qual um cidadão é considerado adulto e pode sofrer penas sem atenuantes do Estado em caso de delitos" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Maioridade penal aos 16 anos -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding">http://bit.ly/1C4AWe8</p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Reserva de vagas em universidades e concursos públicos por critérios étnicos ou sócio-econômicos" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Política de cotas -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding">Alega que estimulam o ódio entre brasileiros e que, em muitos casos, são injustas entre os próprios cotistas - http://bit.ly/1pjQy9x</p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Adoção de crianças por casais de pessoas do mesmo sexo" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Adoção por casais gays -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding">Entrevista: http://goo.gl/5lc0Eg</p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Permissão de uso da maconha para fins recreativos e medicinais" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Legalização da maconha -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Unificação das polícias civil e militar em uma polícia única e civil" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Desmilitarização da polícia -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="" ng-show="q.questao.texto" class="ng-hide"><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Legalização do aborto -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="" ng-show="q.questao.texto" class="ng-hide"><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Pena de morte -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Bônus salarial para professores cujas escolas atinjam metas de qualidade de ensino" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Meritocracia para professores -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Uso de força e de armas não-letais de forma intensa para coibir protestos, especialmente de Black Blocs" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Ação policial ostensiva em manifestações -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Retirada de moradias irregulares de população carente em áreas de proteção ambiental" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Remoção de casas populares em reservas ambientais -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo -->
                        <button class="bt-secao btn btn-default ng-hide" ng-show="false">ver todas</button>
                	</li><!-- end ngRepeat: (grupo, qGrupo) in questoes --><li ng-repeat="(grupo, qGrupo) in questoes" class="ng-scope">
                        <a class="pull-right" href="#!/opinioesfederais"><div class="editar"></div></a>
                        <h3 ng-show="grupo==&quot;0&quot;" class="ng-hide">Temas Gerais</h3>
                        <h3 ng-show="grupo==&quot;1&quot;" class="">Temas Federais</h3>
                        <h3 ng-show="grupo==&quot;2&quot;" class="ng-hide">Temas Estaduais</h3>
                        <h3 ng-show="grupo==&quot;3&quot;" class="ng-hide">Temas Municipais</h3>

                        <a ng-show="qGrupo.length == 0" href="#!/opinioesfederais" class="ng-hide">Editar opiniões</a>

                        <!-- ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Programa de ajuda financeira a famílias pobres que mantenham seus filhos vacinados e na escola" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Bolsa-família -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding">“O Bolsa Família nada mais é que um projeto para tirar dinheiro de quem produz e dar para quem se acomoda, para que use seu título de eleitor para manter quem está no poder. "http://pp.org.br/noticias/453/130930/BolsonaroCriticaListaFechadaEVotoFacultativoEPedeTransicao/</p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Programa criado no governo Dilma que estimula a importação de médicos estrangeiros para suprir a carência de profissionais, especialmente nas periferias e no interior" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Programa Mais Médicos -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding">http://youtu.be/eOAzwd-sIZs</p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Plano que obriga o governo federal, estados e municípios a elevar, num prazo de 10 anos, o investimento em educação a 10% do PIB" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>10% do PIB para educação -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Modelo de votação para deputados e vereadores, que calcula a quantidade de cadeiras de cada coligação de acordo com o número de votos recebidos por seus candidatos e legendas. Os candidatos mais votados assumem essas cadeiras" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Modelo atual de voto proporcional -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding parcialmente">
                                        Concorda parcialmente
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Permissão de eleição de presidentes, governadores e prefeitos por um segundo mandato" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Reeleição para cargos executivos -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Criação de um fundo de recursos públicos destinado a partidos políticos, para que façam suas campanhas eleitorais" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Financiamento público de campanha -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Construção da usina hidrelétrica de Belo Monte no Pará, apesar do seu impacto ambiental" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Usina de Belo Monte -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Uso do aumento da taxa básica de juros para forçar a diminuição do consumo da população e, consequentemente, a queda da inflação" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Aumento de juros para controlar a inflação -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Criação de mecanismos que permitam ao Estado assegurar que a imprensa, a TV e o rádio sigam as políticas públicas determinadas para o setor" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Controle social da mídia -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Política que desestimula aposentadorias precoces, aplicando um multiplicador que tende a diminuir os ganhos previdenciários de quem se aposenta cedo" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Fator previdenciário -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Gestão do Banco Central independente do poder executivo, de forma a nomear seu próprio presidente e tomar decisões financeiras, como o controle da taxa de juros, sem interferência do governo" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Independência do Banco Central -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding parcialmente">
                                        Concorda parcialmente
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo -->
                        <button class="bt-secao btn btn-default ng-hide" ng-show="false">ver todas</button>
                	</li><!-- end ngRepeat: (grupo, qGrupo) in questoes --><li ng-repeat="(grupo, qGrupo) in questoes" class="ng-scope">
                        <a class="pull-right" href="#!/opinioesestaduais"><div class="editar"></div></a>
                        <h3 ng-show="grupo==&quot;0&quot;" class="ng-hide">Temas Gerais</h3>
                        <h3 ng-show="grupo==&quot;1&quot;" class="ng-hide">Temas Federais</h3>
                        <h3 ng-show="grupo==&quot;2&quot;" class="">Temas Estaduais</h3>
                        <h3 ng-show="grupo==&quot;3&quot;" class="ng-hide">Temas Municipais</h3>

                        <a ng-show="qGrupo.length == 0" href="#!/opinioesestaduais" class="ng-hide">Editar opiniões</a>

                        <!-- ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Política de pacificação de áreas sob domínio do crime organizado da criação de polícias comunitárias" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>UPPs -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding parcialmente">
                                        Concorda parcialmente
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Recolhimento forçado de moradores de rua para abrigos municipais" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Remoção compulsória de moradores de rua -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Extensão do metrô do Rio em uma linha única da Pavuna à Barra, com ligação das linhas 1 e 2 pela Cidade Nova, e das linhas 1 e 4 pela Gávea" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Expansão do metrô em linha única, sem baldeação -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="Terceirização do atendimento das UPAs para Organizações Sociais - entidades privadas sem fins lucrativos que gerenciam orçamentos públicos" ng-show="q.questao.texto" class=""><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Administração das UPAs por Organizações Sociais -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding parcialmente">
                                        Concorda parcialmente
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="" ng-show="q.questao.texto" class="ng-hide"><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Olimpíadas no Rio -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding concorda">
                                        Concorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="ng-hide">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo --><div class="row ng-scope" ng-repeat="q in qGrupo">
                            <div class="col-sm-12">
                                <p class="enunciado ng-binding">
                                	<a href="#" data-toggle="tooltip" title="" ng-show="q.questao.texto" class="ng-hide"><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tooltip.png"></a>Cobrança da tarifa da CEDAE mesmo quando não há tratamento de esgoto -
                                	<span ng-class="{concorda:q.resposta==4,parcialmente:q.resposta==3||q.resposta==2,discorda:q.resposta==1}" class="ng-binding discorda">
                                        Discorda
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda.png" ng-show="q.resposta==4" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/concorda-parcialmente.png" ng-show="q.resposta==3" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda-parcialmente.png" ng-show="q.resposta==2" class="ng-hide">
                                        <img src="https://s3.amazonaws.com/prd-repolitica/0static/img/opinioes/discorda.png" ng-show="q.resposta==1" class="">
                                    </span>
                                </p>
                                <p class="ng-binding"></p>
                            </div>
                        </div><!-- end ngRepeat: q in qGrupo -->
                        <button class="bt-secao btn btn-default ng-hide" ng-show="false">ver todas</button>
                	</li><!-- end ngRepeat: (grupo, qGrupo) in questoes -->
                </ul>
            </div>
            <div class="secao ng-hide" id="atuacao" ng-show="politico.urlexcelencias">
                <p class="pull-right mais-detalhes">mais detalhes: <a class="pull-right" href="" target="_blank">portal Excelências</a></p>
                <h2><img src="https://s3.amazonaws.com/prd-repolitica/0static/img/icones/tit-atuacao.png">Atuação</h2>
                <div class="row">
                    <div class="col-xs-3">
                        <p>Projetos irrelevantes</p>
                    </div>
                    <div class="col-xs-9">
                        <p class="ng-binding">
                            <span class="concorda ng-binding">%</span><br>
                            Apresentados: <br>
                            Irrelevantes: 
                        </p>
                    </div>
                </div>
                <div class="row">
                    <div class="col-xs-3">
                        <p>Assiduidade</p>
                    </div>
                    <div class="col-xs-9">
                        <p class="ng-binding">
                            <span class="discorda ng-binding">%</span><br>
                            Presenças: <br>
                            Faltas justificadas: <br>
                            Faltas não-justificadas: <br>
                        </p>
                    </div>
                </div>
                <div class="row">
                    <div class="col-xs-3">
                        <p>Ocorrências na justiça</p>
                    </div>
                    <div class="col-xs-9">
                        <p ng-show="showOcorrencias" class="ng-hide">
                            <span class="concorda" ng-show="!showOcorrencias">Nenhuma!</span>
                        </p>
                        <!-- ngRepeat: ocorrencia in politico.ocorrencias -->
                    </div>
                </div>
            </div>
                <!--
            <div class="secao" id="avaliacoes" ng-show="false">
                <h2><img src="/img/icones/tit-avaliacoes.png" />Avaliações</h2>
                <button class="btn btn-lg bt-secao btn-primary">Escrever uma avaliação</button>
                <div id="carousel-example-generic" class="carousel slide" data-ride="carousel">
                    <!-- Indicators -->                                                              <!--
                    <ol class="carousel-indicators">
                        <li data-target="#carousel-example-generic" data-slide-to="0" class="active"></li>
                        <li data-target="#carousel-example-generic" data-slide-to="1"></li>
                        <li data-target="#carousel-example-generic" data-slide-to="2"></li>
                    </ol>
                    <!-- Wrapper for slides -->                                                   <!--
                    <div class="carousel-inner">
                        <div class="item active">
                            <div class="avaliacao">
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <img src="/img/icones/estrelas-2.png" /><div class="clearfix"></div>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                            <div class="avaliacao">
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <img src="/img/icones/estrelas-4.png" /><div class="clearfix"></div>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                        </div>
                        <div class="item">
                            <div class="avaliacao">
                                <img src="/img/icones/estrelas-2.png" />
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                            <div class="avaliacao">
                                <img src="/img/icones/estrelas-2.png" />
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                        </div>
                        <div class="item">
                            <div class="avaliacao">
                                <img src="/img/icones/estrelas-2.png" />
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                            <div class="avaliacao">
                                <img src="/img/icones/estrelas-2.png" />
                                <p class="pull-right mais-detalhes"><a class="pull-right" href="">denunciar</a></p>
                                <h5>Um cara ético e responsável <small>por <a href="">Fulano de Tal</a></small></h5>
                                <p>Fernando Gabeira é laro que não, e mesmo se cheirasse não te diria. Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria Evita a intervenção do governo na economia, buscando a liberdade de mercado. Claro que não, e mesmo se cheirasse não te diria.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
             -->
            <div class="secao" id="propostas">
                <a class="pull-right" href="#!/propostas"><div class="editar"></div></a>
                <h2><img src="/img/icones/tit-propostas.png">Propostas</h2>
                <div class="row vazio" ng-show="!politico.propostas">
                    <img src="/img/vazio/propostas.png">
                    <p class="ng-binding">
                        Como Jair Bolsonaro vai melhorar o Brasil?
                    </p>
                    <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/propostas'">Incluir propostas do político</button>
                </div>
                <ul class="propostas">
                    <!-- ngRepeat: proposta in politico.propostas -->
                </ul>
                <button class="bt-secao btn btn-default ng-hide" ng-show="false">ver todas</button>
            </div>
        
            <div class="secao" id="videos">
                <a class="pull-right" href="#!/videos"><div class="editar"></div></a>
                <h2><img src="/img/icones/tit-videos.png">Vídeos</h2>

                <div class="row vazio ng-hide" ng-show="!politico.videos">
                    <img src="/img/vazio/videos.png">
                    <p>
                        Discursos? Micos? Propaganda eleitoral?
                    </p>
                    <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/videos'">Incluir videos do político</button>
                </div>

                <div class="videos" ng-show="politico.videos">
                	<div class="row">
                        <!-- ngRepeat: video in politico.videos --><div ng-repeat="video in politico.videos" class="col-md-4 ng-scope">
                            <iframe width="200" height="113" ng-src="//www.youtube.com/embed/2zTwmzpmfhc" frameborder="0" allowfullscreen="" src="//www.youtube.com/embed/2zTwmzpmfhc"></iframe>
                            <h5 class="ng-binding">Bolsonaro em 4 minutos</h5>
                        </div><!-- end ngRepeat: video in politico.videos --><div ng-repeat="video in politico.videos" class="col-md-4 ng-scope">
                            <iframe width="200" height="113" ng-src="//www.youtube.com/embed/SWjJG7Mmakg" frameborder="0" allowfullscreen="" src="//www.youtube.com/embed/SWjJG7Mmakg"></iframe>
                            <h5 class="ng-binding">O vídeo do Bolsonaro que a imprensa escondeu</h5>
                        </div><!-- end ngRepeat: video in politico.videos -->
                    </div>
                </div>
                <button class="bt-secao btn btn-default ng-hide" ng-show="verTodasVideos">ver todos</button>
             </div>        
    
        	<div class="secao" id="dadospessoais">
                <a class="pull-right" href="#!/dadospessoais"><div class="editar"></div></a>
                <h2><img src="/img/icones/tit-dadospessoais.png">Dados pessoais</h2>
                <div class="row vazio ng-hide" ng-show="!showDadosPessoais">
                    <img src="/img/vazio/dadospessoais.png">
                    <p>
                        Idade, profissão, estado civil e outras intimidades
                    </p>
                    <button class="btn btn-default bt-secao btn-lg" onclick="location='#!/dadospessoais'">Editar dados pessoais</button>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Nome</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">Jair Messias Bolsonaro</p>
                    </div>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Idade</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">61 anos (21/03/55)</p>
                    </div>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Naturalidade</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">Campinas / SP</p>
                    </div>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Estado civil</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">Casado(a)</p>
                    </div>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Ocupação</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">Deputado</p>
                    </div>
                </div>
                <div class="row" ng-show="showDadosPessoais">
                    <div class="col-sm-3 topico">
                        <p>Escolaridade</p>
                    </div>
                    <div class="col-sm-9">
                        <p class="ng-binding">Superior Completo</p>
                    </div>
                </div>
            </div>
                                               <!--
            <div class="secao" id="similares" ng-show="false">
                <h2><img src="/img/icones/tit-similares.png" />Políticos similares</h2>
                <ul class="similares">
                    <li>
                        <a href=""><img src="/img/alexandre-padilha-sm.jpg" class="foto-politico-sm" /> Michel Temer</a>
                    </li>
                    <li>
                        <a href=""><img src="/img/alexandre-padilha-sm.jpg" class="foto-politico-sm" /> Michel Temer</a>
                    </li>
                    <li>
                        <a href=""><img src="/img/alexandre-padilha-sm.jpg" class="foto-politico-sm" /> Michel Temer</a>
                    </li>
                </ul>
            </div>                                 -->
            <div class="editores">
                <p ng-show="politico.editores &amp;&amp; politico.editores.length > 0" class="">Editores: <!-- ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Rodrigo Rego</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Raphael Ng</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Hugo Mentzingen</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Patricia</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Igor Wassiljew</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">bolsa</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="">,</span></span><!-- end ngRepeat: editor in politico.editores --><span ng-repeat="editor in politico.editores" class="ng-scope">
                    <span ng-show="!!editor.nome" class="ng-binding">Rafael C. Ramos</span>
                    <span ng-show="!$last &amp;&amp; !!editor.nome" class="ng-hide">,</span></span><!-- end ngRepeat: editor in politico.editores --></p>
            </div>
        </div>