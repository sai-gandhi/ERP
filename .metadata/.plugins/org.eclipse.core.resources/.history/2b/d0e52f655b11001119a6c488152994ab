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
@Table(name="announcement")
@Setter
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Announcement {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name="Title")
	private String title;
	
	@Column(columnDefinition = "TEXT")
	private String message;
	
	@Column(name="Target_Type")
	private String targetType;
	
	@Column(name="Target_ID")
	private Long targetId;
	
	@ManyToOne
	@JoinColumn(name="cerated_by")
	private User createBy;

}
