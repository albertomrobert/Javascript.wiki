	<script>

			$(document).ready(function(){
					
				$("#verde").click(function(){
				$("#titulo").text("VERDE");
					
				})
				
				$("#rojo").click(function(){
				$("#titulo").text("ROJO");
					
				})
				
				$("#amarillo").click(function(){
				$("#titulo").text("AMARILLO");
					
				})
				
				$("#azul").click(function(){
				$("#titulo").text("AZUL");
					
				})

				
			})
			
	</script>
	
	<style>

		p, h1, h4 { text-align: center; }
		
		table {
			
			border: 12px solid #555;
			margin: 100px auto;
			width: 400px;
			height: 400px;
			padding: 3px;
			background: #444;
			border-spacing: 12px;
			-webkit-border-radius: 100%;
			-moz-border-radius: 100%;			/* Comptibilidad con firefox */
			border-radius: 100%;
			-moz-box-shadow: 0px 25px 0px #222;
			-webkit-box-shadow: 0px 25px 0px #222;
			box-shadow: 0px 25px 0px #222, 0px -30px 15px #ccc, inset -3px 3px 50px #222;
			
		}
		
		#medio {

			color: white;			
			border: 12px solid #444;
			margin: -200px auto;
			width: 120px;
			height: 120px;
			background: #555;
			



			z-index: 10000;
			-webkit-border-radius: 100%;
			-moz-border-radius: 100%;			/* Comptibilidad con firefox */
			border-radius: 100%;
			
		}
		
		#verde {
					
			background: #9dd53a; /* Old browsers */
			background: -webkit-gradient(linear, 0 0, 0 100%, from(#9dd53a), color-stop(0.5, #a1d54f), color-stop(0.51, #80c217), to(#7cbc0a));
			background: -webkit-linear-gradient(#9dd53a 0%, #a1d54f 50%, #80c217 51%, #7cbc0a 100%);
			background: -moz-linear-gradient(#9dd53a 0%, #a1d54f 50%, #80c217 51%, #7cbc0a 100%);
			background: -o-linear-gradient(#9dd53a 0%, #a1d54f 50%, #80c217 51%, #7cbc0a 100%);
			background: linear-gradient(#9dd53a 0%, #a1d54f 50%, #80c217 51%, #7cbc0a 100%); /* FF3.6-15 */ /* Chrome10-25,Safari5.1-6 */ /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
			filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#9dd53a', endColorstr='#7cbc0a',GradientType=0 ); /* IE6-9 */
			width: 200px;
			-webkit-border-top-left-radius:: 100%;
			-moz-border-top-left-radius:: 100%;			/* Comptibilidad con firefox */
			border-top-left-radius: 100%;
			-moz-box-shadow: 0px 6px 0px #4f9124;
			-webkit-box-shadow: 0px 6px #4f9124;
			box-shadow: -0px 6px #4f9124;
			position: relative;
			left: 2px;
					
				}
		
		#verde:hover {
			
			-moz-box-shadow:inset -3px 3px 100px #fff;
			-webkit-box-shadow:inset -3px 3px 100px #fff;
			box-shadow:inset 0px 0px 150px #fff;
			position:relative;
			top: 6px;
			
		}

		#rojo {
					
			background: #f85032; /* Old browsers */
			background: -webkit-gradient(linear, 0 0, 0 100%, from(#f85032), color-stop(0.5, #f16f5c), color-stop(0.51, #f6290c), color-stop(0.71, #f02f17), to(#e73827));
			background: -webkit-linear-gradient(#f85032 0%, #f16f5c 50%, #f6290c 51%, #f02f17 71%, #e73827 100%);
			background: -moz-linear-gradient(#f85032 0%, #f16f5c 50%, #f6290c 51%, #f02f17 71%, #e73827 100%);
			background: -o-linear-gradient(#f85032 0%, #f16f5c 50%, #f6290c 51%, #f02f17 71%, #e73827 100%);
			background: linear-gradient(#f85032 0%, #f16f5c 50%, #f6290c 51%, #f02f17 71%, #e73827 100%); /* FF3.6-15 */ /* Chrome10-25,Safari5.1-6 */ /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
			filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#f85032', endColorstr='#e73827',GradientType=0 ); /* IE6-9 */
			copy
			width: 200px;
			-webkit-border-top-right-radius:: 100%;
			-moz-border-top-right-radius:: 100%;			/* Comptibilidad con firefox */
			border-top-right-radius: 100%;
			-moz-box-shadow: 0px 6px 0px #891818;
			-webkit-box-shadow: 0px 6px #891818;
			box-shadow: 0px 6px #891818;
			position: relative;
			right: 2px;
					
		}
		
		#rojo:hover {
			
			background-color: #fc6a6a;
			box-shadow: 0px 0px #000;
			-moz-box-shadow:inset -3px 3px 100px #ffffff;
			-webkit-box-shadow:inset -3px 3px 100px #ffffff;
			box-shadow:inset -3px 3px 100px #ffffff;
			position:relative;
			top: 6px;
			
		}

		#amarillo {
					
			background: #fceabb; /* Old browsers */
			background: -webkit-gradient(linear, 0 0, 0 100%, from(#fceabb), color-stop(0.5, #fccd4d), color-stop(0.51, #f8b500), to(#fbdf93));
			background: -webkit-linear-gradient(#fceabb 0%, #fccd4d 50%, #f8b500 51%, #fbdf93 100%);
			background: -moz-linear-gradient(#fceabb 0%, #fccd4d 50%, #f8b500 51%, #fbdf93 100%);
			background: -o-linear-gradient(#fceabb 0%, #fccd4d 50%, #f8b500 51%, #fbdf93 100%);
			background: linear-gradient(#fceabb 0%, #fccd4d 50%, #f8b500 51%, #fbdf93 100%); /* FF3.6-15 */ /* Chrome10-25,Safari5.1-6 */ /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
			filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#fceabb', endColorstr='#fbdf93',GradientType=0 ); /* IE6-9 */
			width: 200px;
			-webkit-border-bottom-left-radius:: 100%;
			-moz-border-bottom-left-radius:: 100%;			/* Comptibilidad con firefox */
			border-bottom-left-radius: 100%;
			-moz-box-shadow: 0px 6px 0px #aa8525;
			-webkit-box-shadow: 0px 6px #aa8525;
			box-shadow: -0px 6px #aa8525;
			position: relative;
			left: 2px;
			
		}
		
		#amarillo:hover {
			
			background-color: #ffdb7a;
			box-shadow: 0px 0px #000;
			-moz-box-shadow:inset -3px 3px 100px #ffffff;
			-webkit-box-shadow:inset -3px 3px 100px #ffffff;
			box-shadow:inset -3px 3px 100px #ffffff;
			position:relative;
			top: 6px;
			
		}
		
		#azul {
					
			background: #6db3f2; /* Old browsers */
			background: -webkit-gradient(linear, 0 0, 0 100%, from(#6db3f2), color-stop(0.5, #54a3ee), color-stop(0.51, #3690f0), to(#1e69de));
			background: -webkit-linear-gradient(#6db3f2 0%, #54a3ee 50%, #3690f0 51%, #1e69de 100%);
			background: -moz-linear-gradient(#6db3f2 0%, #54a3ee 50%, #3690f0 51%, #1e69de 100%);
			background: -o-linear-gradient(#6db3f2 0%, #54a3ee 50%, #3690f0 51%, #1e69de 100%);
			background: linear-gradient(#6db3f2 0%, #54a3ee 50%, #3690f0 51%, #1e69de 100%); /* FF3.6-15 */ /* Chrome10-25,Safari5.1-6 */ /* W3C, IE10+, FF16+, Chrome26+, Opera12+, Safari7+ */
			filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#6db3f2', endColorstr='#1e69de',GradientType=0 ); /* IE6-9 */
			width: 200px;
			-webkit-border-bottom-right-radius:: 100%;
			-moz-border-bottom-right-radius:: 100%;			/* Comptibilidad con firefox */
			border-bottom-right-radius: 100%;
			-moz-box-shadow: 0px 6px 0px #174e77;
			-webkit-box-shadow: 0px 6px #174e77;
			box-shadow: 0px 6px #174e77;
			position: relative;
			right: 2px;
					
			}
		
		#azul:hover {
			
			background-color: #6fbcf7;
			box-shadow: 0px 0px #000;
			-moz-box-shadow:inset -3px 3px 100px #ffffff;
			-webkit-box-shadow:inset -3px 3px 100px #ffffff;
			box-shadow:inset -3px 3px 100px #ffffff;
			position:relative;
			top: 6px;
			
		}
		
	</style>
	
</head>
<body>


	<table>
	
		<tr>
			<td id="verde"></td>
			<td id="rojo"></td>
		</tr>
	
		<tr>
			<td id="amarillo"></td>
			<td id="azul"></td>
		</tr>
	
	</table>
	
	<divid="medio"><h4><br><br>SIMON</h4></td></div>

	
	<h1 id="titulo"></h1>
	
</body>
</html>