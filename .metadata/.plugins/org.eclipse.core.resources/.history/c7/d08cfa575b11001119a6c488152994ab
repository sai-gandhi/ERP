package com.project.student.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name="students")
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class Student {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name="Roll_Number")
	private String rollNumber;
	
	@Column(name="Address")
	private String address;
	
	@Column(name="Date_of_Birth")
	private String dateofBirth;
	
	@ManyToOne
	@JoinColumn(name="user_id")
	private User user;
	
	@ManyToOne
	@JoinColumn(name="class_id")
	private ClassEntity classEntity;
	
	@ManyToOne
	@JoinColumn(name="section_id")
	private Section section;
	
	@ManyToOne
	@JoinColumn(name="parent_id")
	private Parent parent;

}
