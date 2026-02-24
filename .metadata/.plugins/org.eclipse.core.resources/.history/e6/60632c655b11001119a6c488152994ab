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
@Table(name="fee_payments")
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class FeePayment {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	@Column(name="Ammount_Paid")
	private Double ammountPaid;
	
	@Column(name="Payment_Date")
	private String paymentDate;
	
	@Column(name="FEE_Status")
	private String status;
	
	@ManyToOne
	@JoinColumn(name="student_id")
	private Student student;

}
