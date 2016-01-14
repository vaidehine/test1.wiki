package com.javacode.musicstore;

import java.io.IOException;

import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

import com.javacode.musicstore.CDLDao;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class CDListingServlet
 */
@WebServlet("/CDListingServlet")
public class CDListingServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;

	/**
	 * @see HttpServlet#HttpServlet()
	 */
	public CDListingServlet() {
		super();
		// TODO Auto-generated constructor stub
	}

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse
	 *      response)
	 */
	protected void doGet(HttpServletRequest request,
			HttpServletResponse response) throws ServletException, IOException {
		// TODO Auto-generated method stub

		try {
			String title = request.getParameter("title");
			String artist = request.getParameter("artist");
			String genre = request.getParameter("genre");
			

			List<CDListing> cdlist = CDLDao.list();
			request.setAttribute("cdlist", cdlist); // Will be available as
													// ${cdlist} in JSP
			request.getRequestDispatcher("display.jsp").forward(request,
					response);
		} catch (SQLException e) {
			throw new ServletException("Cannot obtain cdlist from DB", e);
		}

	}

}










package com.javacode.musicstore;

import java.awt.List;
import java.sql.*;  
import java.util.ArrayList;

public class CDLDao {  
  
	private static final ResultSet resultSet = null;

	public static ArrayList<CDListing> list() throws SQLException {
        ArrayList<CDListing> cdlist = new ArrayList<CDListing>();

        try {
        		
        		Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");  
            	Connection con=DriverManager.getConnection("jdbc:sqlserver://10.10.201.43:1433;databaseName=Practice","scanseedev","span@12345");  
            	Statement stmt=con.createStatement();  
            	ResultSet rs=stmt.executeQuery("select * from cd where title=? artist=? genre=?;");  
            	while (resultSet.next())
            	{
                CDListing cdl = new CDListing();
                cdl.setTitle(resultSet.getString("title"));
                cdl.setArtist(resultSet.getString("artist"));
                cdl.setGenre(resultSet.getString("genre"));
                
                cdlist.add(cdl);
            }
        }
            	catch(Exception e){
            		e.printStackTrace();
            }
        

        return cdlist;
    }
  
}  