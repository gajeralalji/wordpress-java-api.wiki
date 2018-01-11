## Welcome to the wordpress-java-api wiki!

* Simply use WP_Client class, initialize with your base wordpress URL and call methods.

`WP_Client wp= new WP_Client("http://localhost/wordpress/wp-json/wp/v2/");`
		
		`try {`
			
			`System.out.println( "First Post Title: " + wp.getPosts().getPost().get(0).getTitle().getRendered());`
			`System.out.println( "First Post Title: " + wp.getPostById("2").getTitle().getRendered());`

			
		`} catch (Exception e) {`
			`// TODO Auto-generated catch block`
			`e.printStackTrace();`
		`}`