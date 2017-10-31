`verifySkuStocks = function() {`
 `$('body').on('click', '.x-buy-prd .x-variations label', function(event) {`
  `var index = $(this).prevAll('label').length;`
  `var qtd = skuJson_0.skus[index].availablequantity;`
   `console.log(qtd);`
  `if(skuJson_0.skus[index].availablequantity <= 3 && skuJson_0.skus[index].availablequantity > 0){`

  `var pecas = qtd == 1 ? ' peça' : ' peças';`
  `var restam = qtd == 1 ? ' Resta ' : ' Restam ';`
  `if($('.x-restantes').length){`
     `$('.x-restantes span').text(restam + qtd + pecas);`
    `}`
    `else{`
     `$('.x-btn-buy').before('<div class="x-restantes" style=" border: 1px solid #e41111; padding: 5px; text-align: center; margin-top: 15px;"><span style=" color: #e41111; font-size: 15px;">'+ restam +' '+ qtd +' '+pecas+'</span></div>');`
    `}`
   `}`
   `else{`
    `$('.x-restantes').remove();`
   `}`
  
 `});`
`}`
