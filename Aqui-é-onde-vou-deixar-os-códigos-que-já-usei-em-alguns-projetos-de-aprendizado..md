Código para realizar calculo de soma em Java na IDE NetBeans 8.0.2:

Primeiramente devesse adicionar dois componentes label e três caixas de texto, para o primeiro e segundo valor e a terceira para o resultado. Depois trocar o nome das variaves das caixas de texto.
Depois adicionar o segundo código em um botão:

float resultado = Float.parseFloat(tfPrimeiroNumero.getText()) + Float.parseFloat(tfSegundoNumero.getText());
    lResultado.setText(String.valueOf(resultado));
com esse código ele soma os valores numéricos das duas caixas de texto e passa o resultado para a caixa de texto resultado.

end;

Código para chamar outro formulário em Delphi:

primeiramente declaramos a variável para o formulário que queremos chamar.

var frm : TForm5;

Depois digitamos o seguinte código:
begin
frm:= TForm5.Create(nil);
  frm.ShowModal(procedure(ModalResult: TModalResult)
    begin
      if ModalResult = mrOK then
      frm.DisposeOf;
      end); 

o ShowModal faz com que o usuário não consiga interagir com o formulário que está atrás.


Código para chamar o WhatsApp no seu aplicativo:

Primeiro declaramos a seguinte váriavel:

var uri:string;
{$IFDEF ANDROID}
            Intent : JIntent;
{$ENDIF ANDROID}

Depois digitamos o seguinte código:

begin
     begin
     uri:='https://www.google.com.br/maps/@1;';
      try
        Intent := TJIntent.JavaClass.init
        (TJIntent.JavaClass.ACTION_VIEW,
        TJnet_Uri.JavaClass.parse(StringToJString
        (TIdURI.URLEncode(uri))));
         SharedActivity.startActivity(Intent);
         except on E: Exception do
           ShowMessage (E.Message);
           end;

      end;

Código para chamar o Google Maps para o seu aplicativo:

Primeiro declaramos a seguinte váriavel:

var uri:string;
{$IFDEF ANDROID}
            Intent : JIntent;
{$ENDIF ANDROID}

Depois digitamos o seguinte código:

begin
     begin
     uri:='https://www.google.com.br/maps/@1;';
      try
        Intent := TJIntent.JavaClass.init
        (TJIntent.JavaClass.ACTION_VIEW,
        TJnet_Uri.JavaClass.parse(StringToJString
        (TIdURI.URLEncode(uri))));
         SharedActivity.startActivity(Intent);
         except on E: Exception do
           ShowMessage (E.Message);
           end;

      end;

