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
@Table(name="marks")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Marks {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name="Exam_Type")
	private String examType;
	
	@Column(name="Marks_Obtained")
	private Integer marksObtained;
	
	@Column(name="Total_marks")
	private Integer totalMarks;
	
	@ManyToOne
	@JoinColumn(name="student_id")
	private Student student;
	
	
	@ManyToOne
	@JoinColumn(name="subject_id")
	private Subject subject;

}
