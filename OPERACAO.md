# Ramo `operacao`: pacote de atualização do Caixa Diário L Auto Cargo

Este ramo guarda, **criptografado**, o pacote de trabalho do painel: o motor, a base acumulada e o manual.
A página publicada continua no ramo `main` e não é afetada.
A senha do pacote **não está em nenhum arquivo**. Ela é fornecida pelo Tiago Almeida.

## Abrir o pacote (início de cada atualização)

```
git clone https://github.com/tdonizete/caixa-diario-lac caixa-diario-lac          # ramo main: publicação
git clone -b operacao --single-branch https://github.com/tdonizete/caixa-diario-lac caixa-diario-lac-op
mkdir pacote && openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass env:PACOTE_SENHA \
  -in caixa-diario-lac-op/pacote.tar.gz.enc | tar xz -C pacote
```

`PACOTE_SENHA` é uma variável de ambiente com a senha. As três pastas (`caixa-diario-lac`, `caixa-diario-lac-op` e `pacote`) ficam lado a lado.
Depois de abrir, leia `pacote/LEIAME.md` inteiro e siga a seção 4.

## Guardar o pacote (fim de cada atualização)

```
cd pacote && bash guardar.sh "Posição DD/MM/AAAA"
```

O comando criptografa o pacote atualizado e substitui a versão anterior neste ramo. Sem esse passo, o próximo dia começa da base antiga.
