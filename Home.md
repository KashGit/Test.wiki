package json
{
  "name": "AppHealthInfo",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "node ./bin/www"
  },
  "dependencies": {
    "async": "^1.5.0",
    "babel-core": "^6.3.17",
    "babel-loader": "^6.2.0",
    "body-parser": "~1.13.2",
    "cookie-parser": "~1.3.5",
    "debug": "~2.2.0",
    "express": "~4.13.1",
    "jade": "~1.11.0",
    "morgan": "~1.6.1",
    "pui-react-notifications": "^3.0.0-alpha.2",
    "react": "^0.14.3",
    "react-dom": "^0.14.3",
    "react-web-notification": "^0.1.2",
    "request": "^2.67.0",
    "serve-favicon": "~2.3.0",
    "socket.io": "^1.3.7",
    "sync-request": "^2.1.0"
  },
  "devDependencies": {
    "babel-preset-es2015": "^6.3.13",
    "babel-preset-react": "^6.3.13",
    "react-hot-loader": "^1.3.0",
    "webpack-dev-server": "^1.14.0"
  }
}

---------
webpackage.json
var path = require('path');
module.exports = {
	entry: "./components/main.jsx",
	output: {
		filename: "public/bundle.js"
	},
	resolve: {
	    alias: {
	      'react': path.join(__dirname, 'node_modules', 'react')
	    },
	    extensions: ['', '.js']
  	},
	module: {
		loaders: [
			{
				test: /\.jsx?$/,
				exclude: /(node_modules|bower_components)/,
				loader: 'babel',
				query: {
					presets: ['react', 'es2015']
				}
			}
		]
	}
};

------app.js
var React = require('react');
module.exports = React.createClass({

	

	onScreenListClick: function(evt) {
        console.log("clicked screen for id" + this.props.screen_id);
        var callBackParentObj = {
        	selected: true,
        	screen_id: this.props.screen_id
        }
        //this.props.callBackParent(true);
        this.props.callBackParent(callBackParentObj);
        //need to call components list by passing in this ID
    },

    checkScreenStatus: function(screen_status) {
        if(screen_status == 1) {
            return <div className="button green">UP</div>
        }
        else {
            return <div className="button red">DOWN</div>     
        }
    },

	render: function() {
		return(
			<li onClick={this.onScreenListClick}><span>{this.props.screen_name}</span>
              <div className="info">
                {this.checkScreenStatus(this.props.screen_status)}
              </div>
            </li> 
		);
	}
});		
----index.html
var express = require('express');
var router = express.Router();



/* GET home page. */
router.get('/', function(req, res, next) {
	console.log('fucking here');
  res.render('index_new.html', { title: 'Express' });
});



module.exports = router;

-----apphealthapi.js--
var fs = require('fs');
var request = require('request');
var configdata = require('./configInfo.json');
function rnd() {
    var num=Math.floor(Math.random()*1000);
    return num;
}

module.exports = function(io,app) {

  console.log("came here as well");
  //Mock Data
  var healthInfo = 
  {
    "screen_status" : [
      {
        "screen_name" : "Dashboard",
        "screen_id" : 1,
        "screen_status" : 1,
        "dependent_services" : [
            {
              "service_name" : "FAS",
              "service_id" : 1,
              "priority_status" : 1,
              "http_status" : 200,
              "http_error_txt" : "",
              "soap_methods" : [
                {
                  "method_name" : "GetFinancialAssetSummaryData",
                  "method_id" : 1,
                  "method_status" : 1
                }
              ]
            },
            {
              "service_name" : "GetCustomGroups",
              "service_id" : 2,
              "priority_status" : 0,
              "http_status" : 200,
              "http_error_txt" : "",
              "soap_methods" : [
              ]
            }
        ]
      }
    ]
  };

  app.get('/api/apphealth', function(req, res) {

    var interval = setInterval(function(){
      // emit to all connected sockets that the user is loading the page
      healthInfo.screen_status[0].screen_id = rnd();
      //io.emit('apphealth', { screen_status: healthInfo });
    },5000);

    res.status(200).json(healthInfo);
  });


  app.get('/api/getapphealth', function(req, res) {

    pre_service_status(true);

    function pre_service_status(send_response) {
      var request = require('request');
      var all_request_status = [];
      var all_screen_status = [];

      for(var i=0; i<configdata.Screens.length;i++) {
        var screen_status = {};
        screen_status.dependent_services = [];
        screen_status.screen_name = configdata.Screens[i].Name;
        screen_status.screen_id = configdata.Screens[i].Id;
        screen_status.screen_status = 1; //TODO: Need to check
        //screen_status.dependent_services = configdata.Screens[i].Dependencies;
        if(configdata.Screens[i].Dependencies != null) {
          for(var p=0;p<configdata.Screens[i].Dependencies.length;p++) {
              screen_status.dependent_services.push(configdata.Screens[i].Dependencies[p]);
          }  
        }
        all_screen_status.push(screen_status);
      }


      for(var j=0;j<configdata.Services.length;j++) {

        request({
            url: configdata.Services[j].Endpoint, //URL to hit
            qs: {entityid: configdata.Services[j].Id}, //Query string data
            method: 'GET'
        }, function(error, response, body){
          if (!error && response.statusCode == 200) {
            var service_status = {};
            service_status.http_status = response.statusCode;
            service_status.service_id = this.href.split("?")[1].split("=")[1];
            all_request_status.push(service_status);
            check_service_status(all_request_status,all_screen_status,send_response);
          }
          if(error) {
            var service_status = {};
            console.log(error);
            service_status.http_status = 500;
            service_status.service_id = this.href.split("?")[1].split("=")[1];
            all_request_status.push(service_status);
            check_service_status(all_request_status,all_screen_status,send_response);
          } 
        })
      }
    }

    function check_service_status(all_request_status,all_screen_status,send_response) {
      if(all_request_status.length == 4) {
        //Now map the screens to the services based on the ID
        for(var i=0; i<all_screen_status.length;i++) {
          for(var z=0;z<all_request_status.length;z++) {
            if(all_screen_status[i].dependent_services != null) {
              if(all_screen_status[i].dependent_services.indexOf(all_request_status[z].service_id) > -1) {
                //all_screen_status[i].dependent_services.push(all_request_status[z]);
                //find index first
                var index = all_screen_status[i].dependent_services.indexOf(all_request_status[z].service_id);
                
                //through the id get the name of the service from the config info xml.
                for(var k=0;k<configdata.Services.length;k++) {
                  if(configdata.Services[k].Id == Number(all_request_status[z].service_id)) {
                    all_request_status[z].service_name = configdata.Services[k].Name;
                  }
                }
                all_screen_status[i].dependent_services[index] = all_request_status[z];
              }  
            }
          }


          //if any of the dependent services are down, set the status of the screen as 0
          if(all_screen_status[i].dependent_services != null) {
            for(var z=0;z<all_screen_status[i].dependent_services.length;z++) {
              if(all_screen_status[i].dependent_services[z].http_status != 200) {
                all_screen_status[i].screen_status = 0;
              }
            }
          }

        }
        if(send_response) {
          res.status(200).json(all_screen_status);      
        }
      }
    }
  });



app.post('/api/postrealtimestatus', function(req, res) {

    var interval = setInterval(function(){
      pre_service_status();
    },15000);  

    res.status(200);



    function pre_service_status() {
      var request = require('request');
      var all_request_status = [];
      var all_screen_status = [];

      for(var i=0; i<configdata.Screens.length;i++) {
        var screen_status = {};
        screen_status.dependent_services = [];
        screen_status.screen_name = configdata.Screens[i].Name;
        screen_status.screen_id = configdata.Screens[i].Id;
        screen_status.screen_status = 1; //TODO: Need to check
        //screen_status.dependent_services = configdata.Screens[i].Dependencies;
        if(configdata.Screens[i].Dependencies != null) {
          for(var p=0;p<configdata.Screens[i].Dependencies.length;p++) {
              screen_status.dependent_services.push(configdata.Screens[i].Dependencies[p]);
          }  
        }
        
        
        all_screen_status.push(screen_status);
      }


      for(var j=0;j<configdata.Services.length;j++) {

        request({
            url: configdata.Services[j].Endpoint, //URL to hit
            qs: {entityid: configdata.Services[j].Id}, //Query string data
            method: 'GET'
        }, function(error, response, body){
          if (!error && response.statusCode == 200) {
            var service_status = {};
            service_status.http_status = response.statusCode;
            service_status.service_id = this.href.split("?")[1].split("=")[1];
            all_request_status.push(service_status);
            check_service_status(all_request_status,all_screen_status);
          }
          if(error) {
            var service_status = {};
            console.log(error);
            service_status.http_status = 500;
            service_status.service_id = this.href.split("?")[1].split("=")[1];
            all_request_status.push(service_status);
            check_service_status(all_request_status,all_screen_status);
          } 
        })
      }
    }

    function check_service_status(all_request_status,all_screen_status) {
      if(all_request_status.length == 4) {
        //Now map the screens to the services based on the ID
        for(var i=0; i<all_screen_status.length;i++) {
          for(var z=0;z<all_request_status.length;z++) {
            if(all_screen_status[i].dependent_services != null) {
              if(all_screen_status[i].dependent_services.indexOf(all_request_status[z].service_id) > -1) {
                //all_screen_status[i].dependent_services.push(all_request_status[z]);
                //find index first
                var index = all_screen_status[i].dependent_services.indexOf(all_request_status[z].service_id);
                
                //through the id get the name of the service from the config info xml.
                for(var k=0;k<configdata.Services.length;k++) {
                  if(configdata.Services[k].Id == Number(all_request_status[z].service_id)) {
                    all_request_status[z].service_name = configdata.Services[k].Name;
                  }
                }
                all_screen_status[i].dependent_services[index] = all_request_status[z];
              }  
            }
          }

          
          //if any of the dependent services are down, set the status of the screen as 0
          if(all_screen_status[i].dependent_services != null) {
            for(var z=0;z<all_screen_status[i].dependent_services.length;z++) {
              if(all_screen_status[i].dependent_services[z].http_status != 200) {
                io.emit('service_screen_error', { screen_name: all_screen_status[i].screen_name });
                all_screen_status[i].screen_status = 0;
              }
            }
          }

        }
        io.emit('apphealth', { screen_status: all_screen_status });
      }
    }
  });

}
----config data----
{
  "Entity" : [
      {
        "Id" : 1001,
        "Name" : "Dashboard",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 1
      },
      {
        "Id" : 1002,
        "Name" : "Financial Assets Summary",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 2
      },
      {
        "Id" : 1003,
        "Name" : "Insurance Detail",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 3
      },
      {
        "Id" : 1004,
        "Name" : "Investment Detail",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 4
      },
      {
        "Id" : 1005,
        "Name" : "Billing Summary",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 5
      },
      {
        "Id" : 1006,
        "Name" : "Scheduled Transactions",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 6
      },
      {
        "Id" : 1007,
        "Name" : "Performance Reports",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 7
      },
      {
        "Id" : 1008,
        "Name" : "CCV Report",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 8
      },
      {
        "Id" : 1009,
        "Name" : "FinancialAssetsSummaryServiceV8",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://localhost:9081/cltccvs/FinancialAssetsSummaryServiceV8",
        "SeqNum" : 0
      },
      {
        "Id" : 1010,
        "Name" : "GetSubjectRelationShipsV2",
        "Owner" : "NMC",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com:80/RelationshipServer/GetSubjectRelationshipsV2",
        "SeqNum" : 0
      },
      {
        "Id" : 1011,
        "Name" : "GetCustomGroupV1",
        "Owner" : "EDAS",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com:80/PortfolioWS/GetCustomGroupV1",
        "SeqNum" : 0
      },
      {
        "Id" : 1012,
        "Name" : "GetSubjectAlerts_v2",
        "Owner" : "EDAS",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com/SubjectAlert/GetSubjectAlerts_v2",
        "SeqNum" : 0
      }
  ],
  "Relation" : [
      {
        "Id" : 5001,
        "ParentRel" : 1001,
        "ChildRel" : 1009,
        "Critical" : "Y"
      },
      {
        "Id" : 5002,
        "ParentRel" : 1009,
        "ChildRel" : 1010,
        "Critical" : "Y"
      },
      {
        "Id" : 5003,
        "ParentRel" : 1009,
        "ChildRel" : 1011,
        "Critical" : "N"
      },
      {
        "Id" : 5004,
        "ParentRel" : 1009,
        "ChildRel" : 1012,
        "Critical" : "N"
      }

  ]
}

---config info--
{
  "Screens" : [
      {
        "Id" : 1001,
        "Name" : "Dashboard",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 1,
        "Dependencies" : ["1009","1010"]
      },
      {
        "Id" : 1002,
        "Name" : "Financial Assets Summary",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 2
      },
      {
        "Id" : 1003,
        "Name" : "Insurance Detail",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 3
      },
      {
        "Id" : 1004,
        "Name" : "Investment Detail",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 4
      },
      {
        "Id" : 1005,
        "Name" : "Billing Summary",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 5
      },
      {
        "Id" : 1006,
        "Name" : "Scheduled Transactions",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 6
      },
      {
        "Id" : 1007,
        "Name" : "Performance Reports",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 7
      },
      {
        "Id" : 1008,
        "Name" : "CCV Report",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "F",
        "ServiceType" : "",
        "Endpoint" : "",
        "SeqNum" : 8
      }
  ],
  "Services" : [
      {
        "Id" : 1009,
        "Name" : "FinancialAssetsSummaryServiceV8",
        "Owner" : "NMC",
        "Contact" : "FSP-NMC-DEV",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://localhost:4000",
        "SeqNum" : 0
      },
      {
        "Id" : 1010,
        "Name" : "GetSubjectRelationShipsV2",
        "Owner" : "NMC",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com:80/RelationshipServer/GetSubjectRelationshipsV2",
        "SeqNum" : 0
      },
      {
        "Id" : 1011,
        "Name" : "GetCustomGroupV1",
        "Owner" : "EDAS",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com:80/PortfolioWS/GetCustomGroupV1",
        "SeqNum" : 0
      },
      {
        "Id" : 1012,
        "Name" : "GetSubjectAlerts_v2",
        "Owner" : "EDAS",
        "Contact" : "IS-EDAS-SUPPORT",
        "EntityType" : "S",
        "ServiceType" : "WS",
        "Endpoint" : "http://ws41test.nml.com:80/PortfolioWS/GetCustomGroupV1",
        "SeqNum" : 0
      }
  ]
}

---index_new.html----
<!-- index.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>AppHealthssss</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.14.1/react.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.14.1/react-dom.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react-bootstrap/0.27.3/react-bootstrap.min.js"></script>
    <script src="http://fb.me/JSXTransformer-0.12.2.js"></script>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css" integrity="sha512-dTfge/zgoMYpP7QbHy4gWMEGsbsdZeCXz7irItjcC3sPUFtf0kuFbDz/ixG7ArTxmDjLXDmezHubeNikyKGVyQ==" crossorigin="anonymous">
    <link rel="stylesheet" href="stylesheets/style.css"
  </head>
  <body>
    <div id="content"></div>
    <div id="navigation"></div>
	<script type="text/jsx" src="navigation.js"></script>		
    <script type="text/jsx" src="status_row.js"></script>
    <script type="text/jsx" src="status_table.js"></script>

		

      

	ReactDOM.render(<HealthData source="http://localhost:3000/api/apphealth"/>, document.getElementById('content'));
    </script>
  </body>
</html>










