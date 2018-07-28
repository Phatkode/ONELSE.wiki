CALENDAR
	CLIENT MODEL>>HTML.TS
			*Create model
			*Export Model

			export class CalendarPostModel {
	
				_id: string;
				calendarPost_id: string;
				calPostEventName: string;
				calPostDescription: string;
				calPostDate: string;
				calPostTime: string;
				calPostLocation: string;
				calPostWebsite: string;
				calPostDuration: string;
				calPostPhone: string;
				calPostEmail: string;
				calPostImageOne?: string;
				calPostImageTwo?: string;
				//  Booleans
				calPostEvents?: boolean;
				calPostEducation?: boolean;
				calPostItemReview?: boolean;
				calPostSmallBizz?: boolean;
				calPostOutdoors?: boolean;
				calPostFamily?: boolean;
				calPostFitness?: boolean;
				calPostDining?: boolean;			}

	HTML>>HTML.TS
			*seed html via Ng

				<div class="container">



      <div class="card text-center">
            <img id="LSE" src="../../../images/LSE2.jpg">
            <div class="btn-dark card-body">


                  <div class="container">



                        <div class="panel panel-default">
                              <div class="panel-body">
                                    <h4><small>POST TO</small>CALENDAR</h4>

                                    <table class="smallTableText">
						<tr>   
							<td>
								<input type="checkbox" name="events" ngModel="{{user.events}}" #events="ngModel">Events
							</td>
							<td><input type="checkbox" name="education" ngModel="{{user.education}}" #education="ngModel" >Education</td>
							<td><input type="checkbox" name="itemReview" ngModel="{{user.itemReview}}" #itemReview="ngModel" >Item Review</td>
						</tr>
						<tr>
							<td><input type="checkbox" name="smallBizz" ngModel="{{user.smallBizz}}" #smallBizz="ngModel" >Small Bizz</td>
							<td><input type="checkbox" name="outdoors" ngModel="{{user.outdoors}}" #outdoors="ngModel" >Outdoors</td>
							<td><input type="checkbox" name="family" ngModel="{{user.family}}" #family="ngModel" value="family">Family</td>						
						</tr>
						<tr> 
							<td><input type="checkbox" name="fitness" ngModel="{{user.fitness}}" #fitness="ngModel">Fitness</td>
							<td><input type="checkbox" name="dining" ngModel="{{user.dining}}" #dining="ngModel">Dining</td>
						</tr>
					</table>




                  <br>
                  <form class="form-group" action="/action_page.php">
                        <div class="form-group">
			               
			                  <input type="text" name="calPostEventName" placeholder="Event Name" required ngModel #eventName="ngModel" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="email" name="calPostDescription" placeholder="email" required ngModel #email="ngModel" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="date" name="calPostDate" required ngModel #userName="ngModel" placeholder="username" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input time="text" name="calPostTime" required ngModel #firstName="ngModel" placeholder="firstName" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="text" name="calPostLocation" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="text" name="calPostWebsite" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="text" name="calPostDuration" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="text" name="calPostEmail" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
			              <div class="form-group">
			                  <input type="text" name="calPostPhone" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
			               <div class="form-group">
			              <formaction="{{baseUrl}}/api/user/{{uid}}/upload?type=calPostImageOne" method="post" enctype="multipart/form-data">
		                                <div>
		                                         <input  name="myFile"   type="file" class="form-control"/>
		                                         <br>
		   		                        </div>
		                        	</formaction>
		                  </div>
		                  <div class="form-group">
			              <formaction="{{baseUrl}}/api/user/{{uid}}/upload?type=calPostImageTwo" method="post" enctype="multipart/form-data">
		                                <div>
		                                         <input  name="myFile"   type="file" class="form-control"/>
		                                         <br>
		   		                        </div>
		                        	</formaction>
		                  </div>
			          	  
			              <div class="form-group">
			                  <input type="file" name="pic" accept="image name="calPostImageTwo" required ngModel #lastName="ngModel" placeholder="lastName" class="form-control">
			              </div>
                              
                        <button [disabled]="f.invalid" type="submit" class="btn btn-success btn-block">Submit</button>
                        <button routerLink="/resource/calendar" type="submit" class="btn btn-danger btn-block">Cancel</button>
                  </form>



            </div>
            <div class="panel-footer"></div>
      </div>
</div>

</div>
<div class="card-footer text-muted">"stick in a bundle; are unbreakable.<p></p><i><small>~ African Proverb"</small></i></div>
</div>




// CSS
.smallTableText{
	font-size: .7rem;
	border-top: none;
	border-bottom: none;
	text-align: left;
	padding: none;
	width: 100%;
}


table .td{
padding: none;
border-top: none;
border-bottom: none;
min-width: unset;
white-space: wrap;
border-collapse:collapse;
border-spacing:0;
}

table{
padding: none;
border-top: none;
border-bottom: none;
min-width: unset;
white-space: wrap;
border-collapse:collapse;
border-spacing:0;
}

table .tr{
padding: none;
border-top: none;
border-bottom: none;
min-width: unset;
white-space: wrap;
border-collapse:collapse;
border-spacing:0;
}


.profileUpload{
	width: 100%;
}


<br><br>
	HTML.TS>>CLIENT.TS
			*databind via Viewchild 
			*seed TS for clientsideTS

import { Component, OnInit, ViewChild } from '@angular/core';
import { NgForm } from '@angular/forms'
import { UserService } from '../../../services/user.service.client'
import { User } from '../../../models/user.model.client'
import { Router } from '@angular/router'
declare var jQuery: any;
import { SharedService } from '../../../services/shared.service.client'

@Component({
  selector: 'app-register',
  templateUrl: './register.component.html',
  styleUrls: ['./register.component.css']
})
export class RegisterComponent implements OnInit {
 
  @ViewChild('f') registerForm: NgForm;

  // personal
  birthday: string;
  email: string;
  userName: string;
  firstName: string;
  lastName: string;
  password: string;
  verifyPassword: string;
  passwordError: boolean;
  usernameError: boolean;
  // business
  businessContact: string;
  businessTitle: string;
  businessName: string;
  businessAddress: string;
  businessIndustry: string;
  businessWebsite: string;
  businessEmail: string;
  businessPhone: string;
  // artist
  artistName: string;
  artistEmail: string;
  socialMedia1: string;
  socialMedia2: string;
  socialMedia3: string;
  artistWebsite: string;
  artistPhone: string;

  constructor(private SharedService: SharedService, private UserService: UserService, private router: Router) { }
  ngOnInit() {
      this.passwordError = false;
      this.usernameError = false;
  }


  closeRegister() {
    jQuery("#register").collapse('hide')
  }


  register(){
  	// personal
    this.birthday = this.registerForm.value.birthday;
    this.email = this.registerForm.value.email;
    this.userName = this.registerForm.value.userName;
    this.firstName = this.registerForm.value.firstName;
    this.lastName = this.registerForm.value.lastName;
  	this.password = this.registerForm.value.password;
  	this.verifyPassword = this.registerForm.value.verifyPassword;
   	// business
  	this.businessContact = this.registerForm.value.businessContact;
  	this.businessTitle = this.registerForm.value.businessTitle;
  	this.businessName = this.registerForm.value.businessName;
  	this.businessAddress = this.registerForm.value.businessAddress;
  	this.businessIndustry = this.registerForm.value.businessIndustry;
  	this.businessWebsite = this.registerForm.value.businessWebsite;
	  this.businessEmail = this.registerForm.value.businessEmail;
  	this.businessPhone = this.registerForm.value.businessPhone;
  	// artist
  	this.artistName = this.registerForm.value.artistName;
  	this.artistEmail = this.registerForm.value.artistEmail;
  	this.socialMedia1 = this.registerForm.value.socialMedia1;
  	this.socialMedia2 = this.registerForm.value.socialMedia2;
  	this.socialMedia3 = this.registerForm.value.socialMedia3;
  	this.artistWebsite = this.registerForm.value.artistWebsite;
  	this.artistPhone = this.registerForm.value.artistPhone;

    if(this.password !== this.verifyPassword) {
        this.passwordError = true;
    } else {
        this.passwordError = false;
        this.UserService.findUserByUsername(this.userName).subscribe(
            (data: any) => {
                if(!data) {
                  const newUser: User = {
                    birthday: this.birthday,
                    email: this.email,
                    userName: this.userName,
                    firstName: this.firstName,
                    lastName: this.lastName,
                    password: this.password,
                    businessContact: this.businessContact,
                    businessTitle: this.businessTitle,
                    businessName: this.businessName,
                    businessAddress: this.businessAddress,
                    businessIndustry: this.businessIndustry,
                    businessWebsite: this.businessWebsite,
                    businessEmail: this.businessEmail,
                    businessPhone: this.businessPhone,
                    // artist
                    artistName: this.artistName,
                    artistEmail: this.artistEmail,
                    socialMedia1: this.socialMedia1,
                    socialMedia2: this.socialMedia2,
                    socialMedia3: this.socialMedia3,
                    artistWebsite: this.artistWebsite,
                    artistPhone: this.artistPhone
                  };
                     
              this.UserService.register(newUser)
             .subscribe(
               (data: User) => {
                   this.SharedService.user = data;
                   console.log(data);
                   this.router.navigate(['/user']);
                  },
                  (error: any) => {
                    this.usernameError = true;
                   }
                  );
                   } else {
                       this.usernameError = true;
                   }
                
            this.closeRegister();
       
          }
        );
    }
  }
}

	CLIENT.TS>>SERVER.JS
			*databind called HTML.TS functions
	SERVER.JS>>DB
			*databind called SERVER.JS functions


WORDOFMOUTH
	CLIENT MODEL>>HTML.TS
			*Create model
			*Export Model
	HTML>>HTML.TS
			*seed html via Ng
	HTML.TS>>CLIENT.TS
			*databind via Viewchild 
			*seed TS for clientsideTS	
	CLIENT.TS>>SERVER.JS
			*databind called HTML.TS functions
	SERVER.JS>>DB
			*databind called SERVER.JS functions


VLOG
	CLIENT MODEL>>HTML.TS
			*Create model
			*Export Model
	HTML>>HTML.TS
			*seed html via Ng
	HTML.TS>>CLIENT.TS
			*databind via Viewchild 
			*seed TS for clientsideTS	
	CLIENT.TS>>SERVER.JS
			*databind called HTML.TS functions
	SERVER.JS>>DB
			*databind called SERVER.JS functions


REQUEST BID
	CLIENT MODEL>>HTML.TS
			*Create model
			*Export Model
	HTML>>HTML.TS
			*seed html via Ng
	HTML.TS>>CLIENT.TS
			*databind via Viewchild 
			*seed TS for clientsideTS	
	CLIENT.TS>>SERVER.JS
			*databind called HTML.TS functions
	SERVER.JS>>DB
			*databind called SERVER.JS functions




