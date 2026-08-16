print("Você foi capturado por um goblin do mal...")
print("Saia da cela e ache um jeito de escapar do castelo!")

def nome_classe():
    print("\nEscolha sua classe:")
    print("1 - Mago")
    print("2 - Elfa")
    print("3 - Samurai")

    while True:
        classe = input("Digite o número da classe: ")

        if classe == "1":
            return "Mago"
        elif classe == "2":
            return "Elfa"
        elif classe == "3":
            return "Samurai"
        else:
            print("Opção inválida, tente novamente.")

def caminho_mago():
    print("\nVocê escolheu a classe Mago.")
    print("\nO que você faz?")
    print("1 - Olhar em volta e analisar o ambiente.")
    print("2 - Gritar como se estivesse agonizando de dor.")
    print("3 - Lançar um feitiço de fogo direto no goblin que está dormindo.")

    escolha_A1 = input("Digite o número da opção:")



    if escolha_A1 == "1":
        print("\nVocê observou que tem uma chave pendurada no pescoço do guarda goblin que está dormindo.")
        
        print("\nO que você faz agora?")

        print("1 - Usar magia de nível 1")
        print("2 - Usar magia de nível 26")
        print("3 - Usar magia de nível 5")

        escolha_A2 = input("Digite o número da opção: ")

        if escolha_A2 == "1":
            print("\nVocê usou uma magia semelhante a telecinese e executou na chave que trouxe até você flutuando sem fazer barulho, você abre sua cela e recupera seu livro de magia(buff), o que te permite teleportar pra fora do castelo")
            print("Você conseguiu concluir o objetivo.🎉 VOCÊ ESCAPOU!")
        elif escolha_A2 == "2":
            print("\nVocê executa uma magia proibida, que consiste em controlar o corpo em quem você lançar a magia, porém sua alma não se adaptou ao organismo de um goblin, fazendo você cair no chão morto, com a alma corrompida.")
            print("O goblin acorda e te mata. Game Over.")
        elif escolha_A2 == "3":
            print("\nVocê usa uma magia de gelo para congelar as barras da cela para poder quebra-las, o barulho não é o suficiente para acordar o guarda goblin, mas você não consegue recuperar o seu livro de magia, o que te obriga a sair pelos fundos e escolher um caminho alternativo.")
            
            print("\nEscolha um caminho:")
            print("1 - Descer as escadas a sua esquerda.")
            print("2 - Subir as escadas a sua direita.")

            escolha_A3 = input("\nDigite o número da opção:")

            if escolha_A3 == "1":
                print("\nVocê encontrou mais prisioneiros em outras celas")
    

                print("\nFaça sua escolha:")
                print("1 - Analisar em volta.")
                print("2 - Apenas ignora-los e sair correndo.")

                escolha_A4 = input("\nDigite o número da opção:")

                if escolha_A4 == "1":
                    print("\nVocê achou um cajado de cristal que pertence a outro mago prisioneiro, você então consegue conjurar uma magia de nível 50, que faz com que você quebre todos os cadeados das celas, libertando os prisioneiros.")
                    print("\nPorém você encontra um esquadrão inteiro de goblins de elite")

                    print("\nFaça sua escolha:")
                    print("1- Lutar como um mago supremo.")
                    print("2- Se acovardar e fugir")

                    escolha_A5 = input("\nDigite o número da opção:")

                    if escolha_A5 == "1":
                        print("Você ajuda seus recém aliados na batalha contra os goblins, porém você é atingido por uma clava bem no meio da nuca, falecendo na mesma hora")
                        print("Game Over.")

                    elif escolha_A5 == "2":
                        print("Você observou que suas chances de sobreviver eram poucas, aproveitou a bagunça para vasculhar mais dos objetos capturados pelos goblins e acabou achando uma pedra com um encantamento que te permite ficar invisivel, aproveitando a brecha, você simplesmente fugiu e saiu com vida.")

                elif escolha_A4 == "2":
                    print("\nVocê se depara com um esquadrão inteiro de goblins de elite, não conseguindo lidar com todos de uma vez, você acaba morrendo sendo brutalmente espancado.")
                    print ("Game Over.")
        

            elif escolha_A3 == "2":
                print("\nVocê achou um frasco de mana no caminho, porém deu de cara com o goblin chefe no topo do castelo.")

                print("\nFaça sua escolha:")
                print("1- Lutar.")
                print("2- Fugir.")

                escolha_A6 = input("\nDigite o número da opção:")

                if escolha_A6 == "1":
                    print("\nGraças a sua poção de mana, você restaurou parte da sua energia mágica.")

                    print("\nFaça sua escolha:")
                    print("1- Usar magia de nível 100.")
                    print("2 - Usar magia de nível 50.")
                    
                    escolha_A7 = input("\nDigite o número da opção:")
                    
                    if escolha_A7 == "1":
                        print("\nVocê lançou um raio de energia com as mãos com todo o seu poder, matando o goblin chefe.")
                        print("\nPorém você passou dos limites e ficou esgotado, morrendo de exaustão no processo.")

                        print("Game Over")
                    
                    elif escolha_A7 == "2":
                        print("\nVocê lança uma magia que consome metade do seu poder, aprisionando o goblin chefe.")
                        print("Após uma dura batalha, você acaba selando seu inimigo e condenando ele ao quinto dos infernos por toda a eternidade")


                elif escolha_A6 == "2":
                    print("\nVocê escolheu fugir:")

                    print("\nFaça a sua escolha:")
                    print("1- Pular do topo do castelo.")
                    print("2 - Lançar uma magia de fuga desesperadamente.")
                    
                    escolha_A8 = input("\nDigite o número da opção:")

                    if escolha_A8 == "1":
                        print("\nVocê infelizmente quebrou suas duas pernas ao pular do castelo e foi recapturado.")
                        print("Game Over.")

                    elif escolha_A8 == "2":
                        print("\nVocê despertou um poder oculto, e conseguiu se teleportar para casa, no reino dos magos.")
                        print("Você conseguiu escapar do castelo com vida, Parabéns!")
                    
                
    elif escolha_A1 == "2":
        print("\nVocê chamou a atenção do goblin que estava dormindo.")
        print("Ele chega próximo da cela para verificar o que aconteceu")

        print("\nFaça sua escolha:")
        print("1- Arrancar a chave do pescoço dele com as mãos.")
        print("2- Jogar um pó mágico nos olhos dele.")


        escolha_B1 = input("\nDigite o número da opção:")
        
        if escolha_B1 == "1":
            print("\nVocês travam uma breve disputa de força.")
            print("Porém você é um mero mago, o goblin tem uma força física superior a sua, fazendo com que ele quebre seu braço.")

            print("\nFaça sua escolha:")
            print("1- Pedir desculpas.")
            print("2- Xingar a mãe dele.")

            
            escolha_B2 = input("\nDigite o número da opção:")

            if escolha_B2 == "1":
                print("\nO goblin apenas resmunga de raiva.")
                print("\nVocê aproveita o momento para pensar em outra coisa")

                print("\nFaça sua escolha:")
                print("1- Usar magia nível 11.")
                print("2- Barganhar com o goblin.")


                escolha_B3 = input("\nDigite o número da opção:")

                if escolha_B3 == "1":
                    print("\nVocê usou uma magia de cura em silêncio, regenerando o seu braço quebrado")
                    print("Você pensa em outras alternativas com mais calma.")

                    print("\nFaça sua escolha:")
                    print("1- Usar magia nível 60.")
                    print("2- Usar magia nível 6.")



                    escolha_B4 = input("\nDigite o número da opção:")

                    if escolha_B4 == "1":
                        print("\nVocê tenta usar uma magia de nível mais avançado, porém você desmaia de exaustão por não possuir muita energia mágica.")
                        print("\nPor achar que você estava morto, o goblin carrega seu corpo até um mar próximo dali e te joga.")

                        print("\nVocê morreu afogado. Game Over.")

                    
                    elif escolha_B4 == "2":
                        print("\nVocê usa magia de ecolização e encontra seu livro de magia.")
                        print("\nGraças a isso, você consegue teleportar o livro de magia até suas mãos.")

                        print("\nVocê se teleportou para fora do castelo e fugiu com vida, Parabéns!!")


                elif escolha_B3 == "2":
                    print("\nSeu nível de Carisma é muito baixo, deixando o goblin ainda mais irritado com a tentativa de puxar conversa")
                    print("\nEle entra na sua cela e te estrangula até vocÊ calar a boca para sempre. Game Over.")


            elif escolha_B2 == "2":
                print("\nVocê deixou ele mais irritado, então ele joga uma Hiena selvagem na sua cela.")
                print("\nVocê foi devorado vivo. Game over")




        elif escolha_B1 == "2":
            print("\nVocê conseguiu desmaiar o guarda goblin com o pó mágico, fazendo com que você pegue a chave que estava no pescoço dele e se libertando.")
            print("\nVocê encontra seu livro de magia(buff) que foi pego pelos goblins, o que te permite teleportar para fora do castelo.")

            print("Você fugiu do castelo, Parabéns!!")



    elif escolha_A1 == "3":
        print("\nVocê errou o feitiço e acordou o guarda goblin! Ele entra na cela e te espanca até a morte")
        print("\nUm mago deve ser sábio e astuto, sua impaciência te levou a  ruína.")

        print("Game Over.")
      





classe_selecionada = nome_classe()

if classe_selecionada == "Mago":
    caminho_mago()
elif classe_selecionada == "Elfa":
    print("\nCaminho da Elfa ainda não foi criado...")
elif classe_selecionada == "Samurai":
    print("\nCaminho do Samurai ainda não foi criado...")

